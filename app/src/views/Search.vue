<template>
    <div class="search">
        <router-link to="/" class="search-title">
            Abctransposer - search by recording
        </router-link>

        <div
            class="recorder-drop-zone"
            :class="{ 'is-dragging': dragActive }"
            @dragover.prevent="handleAudioDragOver"
            @dragleave="handleAudioDragLeave"
            @drop.prevent="handleAudioDrop"
        >
            <RecorderButton
                ref="recorderButton"
                class="mx-auto my-xl-5 pt-5"
                @clickFileUpload="$refs.fileUpload.click()"
            />

            <p class="drop-hint">
                or drag &amp; drop audio-file
            </p>
        </div>

        <input
            id="audio-upload"
            ref="fileUpload"
            type="file"
            accept="audio/*,.mp3,.wav,.ogg,.oga,.opus,.m4a,.aac,.flac,.wma,.aiff,.aif,.webm,.3gp"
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

const NAME_SEARCH_MESSAGE_TYPES = [
    'akkerboom:name-search',
    'folkwiki:name-search',
    'spillefolk:name-search',
];

function normalizeNameSearch(value) {
    return String(value || '')
        .toLocaleLowerCase('de')
        .replace(/['’‘ʼ]/g, '')
        .replace(/[æœøßðþđł]/g, (character) => ({
            æ: 'ae',
            œ: 'oe',
            ø: 'o',
            ß: 'ss',
            ð: 'd',
            þ: 'th',
            đ: 'd',
            ł: 'l',
        }[character]))
        .normalize('NFD')
        .replace(/[\u0300-\u036f]/g, '')
        .trim();
}

function matchesNameResult(result, query) {
    const normalizedQuery = normalizeNameSearch(query);

    if (!normalizedQuery || !result || typeof result !== 'object') {
        return false;
    }

    const setting = result.setting || {};

    const names = [
        result.display_name,
        result.displayName,
        result.name,
        setting.name,
        setting.title,
        ...(Array.isArray(result.aliases) ? result.aliases : []),
    ];

    return names.some((name) => {
        if (typeof name !== 'string') {
            return false;
        }

        const normalizedName = normalizeNameSearch(name);

        return normalizedName &&
            normalizedName.includes(normalizedQuery);
    });
}

function isNameSearchMessage(message) {
    return Boolean(
        message &&
        NAME_SEARCH_MESSAGE_TYPES.includes(message.type),
    );
}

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
            dragActive: false,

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

                window.parent.postMessage(
                    { type: 'abctransposer:ready-for-search' },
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
                if (isNameSearchMessage(pending.message)) {
                    this.runAkkerboomNameQuery(
                        pending.message,
                        pending.origin,
                    );
                } else {
                    this.runFolkwikiContourQuery(
                        pending.message,
                        pending.origin,
                    );
                }
            });
        },

        onSearchError(errorMsg) {
            this.snackbar = true;
            this.snackbarText = errorMsg || 'An error occurred';
        },

        handleFolkwikiMessage(event) {
            if (!ALLOWED_PARENT_ORIGINS.includes(event.origin)) {
                return;
            }

            if (event.source !== window.parent) {
                return;
            }

            const message = event.data;

            if (!message || typeof message !== 'object') {
                return;
            }

            // Folkwiki Results.vue kann seine lokalen Ergebnisse
            // an dieses iframe senden.
            if (message.type === 'folkwiki:additional-results') {
                if (!Array.isArray(message.results)) {
                    return;
                }

                // Vue.set macht die neue Eigenschaft in Vue 2 reaktiv.
                Vue.set(
                    store.state,
                    'folkwikiResults',
                    message.results,
                );

                eventBus.$emit(
                    'folkwikiAdditionalResults',
                    message.results,
                );

                return;
            }

            // Namenssuchanfragen der Partner verarbeiten.
            if (isNameSearchMessage(message)) {
                if (
                    typeof message.requestId !== 'string' ||
                    !message.requestId ||
                    typeof message.query !== 'string' ||
                    !message.query.trim()
                ) {
                    return;
                }

                const normalizedMessage = {
                    ...message,
                    query: message.query.trim(),
                };

                if (!this.indexLoaded) {
                    this.pendingFolkwikiMessages.push({
                        message: normalizedMessage,
                        origin: event.origin,
                    });
                    return;
                }

                this.runAkkerboomNameQuery(
                    normalizedMessage,
                    event.origin,
                );

                return;
            }

            // Folkwikis Kontursuchanfrage verarbeiten.
            if (message.type !== 'folkwiki:search') {
                return;
            }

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

        async runAkkerboomNameQuery(message, targetOrigin) {
            try {
                const backendResults = await ffBackend.runNameQuery(
                    message.query,
                );

                const results = (
                    Array.isArray(backendResults)
                        ? backendResults
                        : []
                ).filter((result) =>
                    matchesNameResult(result, message.query),
                );

                window.parent.postMessage(
                    {
                        type: 'abctransposer:name-results',
                        requestId: message.requestId,
                        results,
                    },
                    targetOrigin,
                );
            } catch (error) {
                window.parent.postMessage(
                    {
                        type: 'abctransposer:name-error',
                        requestId: message.requestId,
                        error: error && error.message
                            ? error.message
                            : 'Abctransposer name search failed',
                    },
                    targetOrigin,
                );
            }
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

        async nameQuery() {
            const query = String(this.textQuery || '').trim();

            if (query.length < 2) {
                this.snackbar = true;
                this.snackbarText = 'The search query is too short';
                return;
            }

            try {
                const backendResults = await ffBackend.runNameQuery(query);

                console.log(
                    '[nameQuery debug]',
                    JSON.stringify(backendResults, null, 2),
                );

                const results = (
                    Array.isArray(backendResults)
                        ? backendResults
                        : []
                ).filter((result) =>
                    matchesNameResult(result, query),
                );

                store.state.lastResults = results;
                Vue.set(store.state, 'lastSearchType', 'name');
                Vue.set(store.state, 'lastNameQuery', query);
                Vue.set(store.state, 'lastContour', null);

                this.$router.push({ name: 'results' });
                eventBus.$emit('childViewActivated');
            } catch (error) {
                console.error(error);
                this.snackbar = true;
                this.snackbarText =
                    error && error.message
                        ? error.message
                        : 'The name search failed';
            }
        },

        placeholderMethod() {
            console.debug('placeholder action');
        },

        advancedMode(mode) {
            store.userSettings.advancedMode = mode;
        },

        handleAudioDragOver() {
            this.dragActive = true;
        },

        handleAudioDragLeave(event) {
            // Der Drag-Zustand bleibt aktiv, wenn der Mauszeiger
            // zwischen Elementen innerhalb des Drop-Bereichs wechselt.
            const nextElement = event.relatedTarget;

            if (
                nextElement &&
                event.currentTarget.contains(nextElement)
            ) {
                return;
            }

            this.dragActive = false;
        },

        async handleAudioDrop(event) {
            this.dragActive = false;

            const files =
                event.dataTransfer &&
                event.dataTransfer.files;

            const file = files && files.length
                ? files[0]
                : null;

            if (!file) {
                return;
            }

            const audioExtensions =
                /\.(mp3|wav|ogg|oga|opus|m4a|aac|flac|wma|aiff|aif|webm|3gp)$/i;

            const isAudioFile =
                (
                    typeof file.type === 'string' &&
                    file.type.startsWith('audio/')
                ) ||
                audioExtensions.test(file.name || '');

            if (!isAudioFile) {
                this.snackbar = true;
                this.snackbarText =
                    'Please drop an audio file, such as an MP3 or WAV.';
                return;
            }

            await this.processAudioFile(file);
        },

        async audioFileChanged(event) {
            const file =
                event.target &&
                event.target.files &&
                event.target.files[0];

            // Ermöglicht, dieselbe Datei später erneut auszuwählen.
            if (event.target) {
                event.target.value = '';
            }

            if (!file) {
                return;
            }

            await this.processAudioFile(file);
        },

        async processAudioFile(file) {
            let audioUrl = null;

            Vue.set(store.state, 'lastSearchType', 'contour');
            Vue.set(store.state, 'lastNameQuery', '');

            try {
                store.setSearchState(store.searchStates.WORKING);

                console.time('file-upload');

                audioUrl = URL.createObjectURL(file);

                const audioData =
                    await audioService.urlToTimeDomainData(audioUrl);

                console.timeEnd('file-upload');

                console.time('feed-pcm-signal');

                await ffBackend.feedEntirePCMSignal(audioData);

                console.timeEnd('feed-pcm-signal');

                await ffBackend.submitFilledBuffer();

                // Bei deaktiviertem Advanced-Modus nur den
                // bestbewerteten Treffer auf der Ergebnisseite zeigen.
                if (
                    !store.userSettings.advancedMode &&
                    Array.isArray(store.state.lastResults)
                ) {
                    store.state.lastResults =
                        store.state.lastResults.slice(0, 1);
                }
            } catch (error) {
                console.error(error);
                this.snackbar = true;
                this.snackbarText =
                    error && error.message
                        ? error.message
                        : 'The audio file could not be processed.';
            } finally {
                if (audioUrl) {
                    URL.revokeObjectURL(audioUrl);
                }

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

.recorder-drop-zone {
    position: relative;
    margin: 0 auto;
    padding: 0.5rem;
    border: 2px dashed transparent;
    border-radius: 12px;
    transition:
        background-color 0.2s ease,
        border-color 0.2s ease;
}

.recorder-drop-zone.is-dragging {
    border-color: #d4135b;
    background-color: rgba(212, 19, 91, 0.08);
}

.drop-hint {
    margin: 10px 0 1rem;
    text-align: center;
    color: #666;
    font-size: 0.9rem;
    pointer-events: none;
}

.tuneProgress {
    max-width: 50%;
    opacity: 1;
}

.Transparent {
    opacity: 0;
}
</style>
