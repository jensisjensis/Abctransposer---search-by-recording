<template>
    <div class="search">
        <router-link to="/" class="search-title">
            Abctransposer - search by recording
        </router-link>

        <RecorderButton
            ref="recorderButton"
            class="mx-auto my-xl-5 pt-5"
            @clickFileUpload="$refs.fileUpload.click()"
        />

        <input
            id="audio-upload"
            ref="fileUpload"
            type="file"
            accept="audio/*"
            style="display: none"
            @change="audioFileChanged"
        >

        <v-container>
            <v-row
                wrap
                justify="center"
            >
                <v-col
                    class="mx-5 pt-8 pb-0"
                    sm="6"
                    md="8"
                >
                    <v-text-field
                        v-model="textQuery"
                        label="Search by name"
                        solo
                        @keypress.enter="nameQuery"
                    >
                        <template #append>
                            <v-icon @click="nameQuery">
                                {{ icons.magnify }}
                            </v-icon>
                        </template>
                    </v-text-field>
                </v-col>
            </v-row>
        </v-container>

        <v-container class="tuneProgress">
            <v-progress-linear
                :class="{ Transparent: indexLoaded }"
                indeterminate
                rounded
            />
        </v-container>

        <v-snackbar
            v-model="snackbar"
            class="text-center"
            :timeout="3000"
        >
            {{ snackbarText }}
        </v-snackbar>
    </div>
</template>

<script>
import Vue from 'vue';
import RecorderButton from '@/components/RecorderButton';
import ffBackend from '@/services/backend';
import audioService from '@/services/audio';
import store from '@/services/store';
import eventBus from '@/eventBus';
import {
    mdiMagnify,
    mdiTimerOutline,
    mdiTimerOffOutline,
} from '@mdi/js';

const ALLOWED_PARENT_ORIGINS = [
    'https://jensisjensis.github.io',
    'http://localhost:8080',
];

export default {
    name: 'SearchView',

    components: {
        RecorderButton,
    },

    data() {
        return {
            snackbar: null,
            snackbarText: null,

            textQuery: '',
            offlineButton: true,
            indexLoaded: store.state.indexLoaded,
            pendingFolkwikiMessages: [],

            icons: {
                magnify: mdiMagnify,
                timerOutline: mdiTimerOutline,
                timerOffOutline: mdiTimerOffOutline,
            },
        };
    },

    created() {
        eventBus.$emit('parentViewActivated');

        window.addEventListener('message', this.handleFolkwikiMessage);
        eventBus.$on('searchError', this.onSearchError);

        if (!this.indexLoaded) {
            eventBus.$on('indexLoaded', this.onIndexLoaded);
        }

        // Sende Ready-Signale nur an erlaubte Origins.
        // Der Browser stellt sie nur zu, wenn die Origin des Parents passt.
        if (window.parent !== window) {
            ALLOWED_PARENT_ORIGINS.forEach((origin) => {
                window.parent.postMessage(
                    { type: 'folkwiki:ready' },
                    origin,
                );

                window.parent.postMessage(
                    {
                        type: 'abctransposer:ready-for-folkwiki-results',
                    },
                    origin,
                );
            });
        }
    },

    beforeDestroy() {
        window.removeEventListener(
            'message',
            this.handleFolkwikiMessage,
        );
        eventBus.$off('indexLoaded', this.onIndexLoaded);
        eventBus.$off('searchError', this.onSearchError);
    },

    methods: {
        onIndexLoaded() {
            this.indexLoaded = true;
            eventBus.$off('indexLoaded', this.onIndexLoaded);

            const pendingMessages =
                this.pendingFolkwikiMessages.slice();

            this.pendingFolkwikiMessages = [];

            pendingMessages.forEach((pending) => {
                this.runFolkwikiContourQuery(
                    pending.message,
                    pending.origin,
                );
            });
        },

        onSearchError(errorMsg) {
            this.snackbar = true;
            this.snackbarText = errorMsg || 'An error occurred';
        },

        handleFolkwikiMessage(event) {
            if (!ALLOWED_PARENT_ORIGINS.includes(event.origin)) return;
            if (event.source !== window.parent) return;

            const message = event.data;

            if (!message || typeof message !== 'object') return;

            // Folkwiki Results.vue can send its local results to this iframe.
            if (message.type === 'folkwiki:additional-results') {
                if (!Array.isArray(message.results)) return;

                // Vue.set keeps the newly added state property reactive in Vue 2.
                Vue.set(
                    store.state,
                    'folkwikiResults',
                    message.results,
                );

                // Lets a mounted view/component react to the received results.
                eventBus.$emit(
                    'folkwikiAdditionalResults',
                    message.results,
                );

                return;
            }

            // Handle Folkwiki's contour-search request.
            if (message.type !== 'folkwiki:search') return;

            if (
                typeof message.contour !== 'string' ||
                !message.contour.trim()
            ) {
                return;
            }

            if (
                typeof message.requestId !== 'string' ||
                !message.requestId
            ) {
                return;
            }

            const normalizedMessage = {
                ...message,
                contour: message.contour.trim(),
            };

            if (!this.indexLoaded) {
                this.pendingFolkwikiMessages.push({
                    message: normalizedMessage,
                    origin: event.origin,
                });
                return;
            }

            this.runFolkwikiContourQuery(
                normalizedMessage,
                event.origin,
            );
        },

        async runFolkwikiContourQuery(message, targetOrigin) {
            try {
                const results = await ffBackend.runTranscriptionQuery(
                    message.contour,
                );

                window.parent.postMessage(
                    {
                        type: 'folkwiki:results',
                        requestId: message.requestId,
                        results,
                    },
                    targetOrigin,
                );
            } catch (error) {
                window.parent.postMessage(
                    {
                        type: 'folkwiki:error',
                        requestId: message.requestId,
                        error: error && error.message
                            ? error.message
                            : 'Contour search failed',
                    },
                    targetOrigin,
                );
            }
        },

        nameQuery() {
            if (this.textQuery.length < 2) {
                this.snackbar = true;
                this.snackbarText = 'The search query is too short';
                return;
            }

            ffBackend.runNameQuery(this.textQuery).then((results) => {
                store.state.lastResults = results;
                this.$router.push({ name: 'results' });
                eventBus.$emit('childViewActivated');
            });
        },

        placeholderMethod() {
            console.debug('placeholder action');
        },

        advancedMode(mode) {
            store.userSettings.advancedMode = mode;
        },

        async audioFileChanged(e) {
            try {
                store.setSearchState(store.searchStates.WORKING);

                console.time('file-upload');
                const file = e.target.files[0];

                if (!file) {
                    return;
                }

                const url = URL.createObjectURL(file);
                const audioData =
                    await audioService.urlToTimeDomainData(url);
                console.timeEnd('file-upload');

                console.time('feed-pcm-signal');
                await ffBackend.feedEntirePCMSignal(audioData);
                console.timeEnd('feed-pcm-signal');

                await ffBackend.submitFilledBuffer();
            } catch (error) {
                console.error(error);
            } finally {
                store.setSearchState(store.searchStates.READY);
            }
        },
    },
};
</script>

<style scoped>
.search-title {
    display: block;
    margin: 20px auto 0;
    text-align: center;
    font-size: 1.5rem;
    font-weight: bold;
    color: inherit;
    text-decoration: none;
}

.tuneProgress {
    max-width: 50%;
    opacity: 1;
}

.Transparent {
    opacity: 0;
}

.noFlexGrow {
    flex-grow: 0;
}
</style>
