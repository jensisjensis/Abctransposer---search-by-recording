<template>
    <v-container class="viewContainerWrapper">
        <h1 class="my-2">
            Results
        </h1>

        <v-list
            v-if="lastResults.length"
            class="resultsTable"
        >
            <ResultRow
                v-for="(result, index) in lastResults"
                :key="getResultKey(result, `local-${index}`)"
                :setting="result.setting || {}"
                :display-name="result.display_name || result.displayName || ''"
                :aliases="result.aliases || []"
                :setting-i-d="getSettingID(result)"
                :score="result.score"
            />
        </v-list>

        <p v-else>
            Record audio to search the melody database.
        </p>

        <section
            v-if="folkwikiResults.length || folkwikiSearchError"
            class="external-results"
        >
            <h2 class="my-2">
                Additional matches from Folkwiki
            </h2>

            <p
                v-if="folkwikiSearchError"
                class="external-error"
            >
                {{ folkwikiSearchError }}
            </p>

            <v-list
                v-if="folkwikiResults.length"
                class="resultsTable"
            >
                <ResultRow
                    v-for="(result, index) in folkwikiResults"
                    :key="getResultKey(result, `folkwiki-${index}`)"
                    :setting="result.setting || {}"
                    :display-name="result.display_name || result.displayName || ''"
                    :aliases="result.aliases || []"
                    :setting-i-d="getSettingID(result)"
                    :score="result.score"
                    :external-url="getFolkwikiUrl(result)"
                />
            </v-list>
        </section>

        <iframe
            ref="folkwikiFrame"
            title="Folkwiki contour search"
            src="https://jensisjensis.github.io/folkwiki-rec/"
            class="hidden-search-frame"
            tabindex="-1"
            aria-hidden="true"
        />
    </v-container>
</template>

<script>
import ResultRow from '@/components/ResultRow';
import store from '@/services/store';

const FOLKWIKI_ORIGIN = 'https://jensisjensis.github.io';

export default {
    name: 'SearchesView',

    components: {
        ResultRow,
    },

    data() {
        return {
            lastResults: store.state.lastResults || [],
            lastContour: store.state.lastContour || null,

            folkwikiReady: false,
            folkwikiRequestId: null,
            folkwikiResults: [],
            folkwikiSearchError: '',
        };
    },

    created() {
        // Register before the iframe sends its ready message.
        window.addEventListener('message', this.handleFolkwikiMessage);
    },

    beforeDestroy() {
        window.removeEventListener(
            'message',
            this.handleFolkwikiMessage,
        );
    },

    methods: {
        getSettingID(result) {
            if (result.settingID != null) {
                return String(result.settingID);
            }

            if (result.setting_id != null) {
                return String(result.setting_id);
            }

            if (
                result.setting &&
                result.setting.tune_id != null
            ) {
                return String(result.setting.tune_id);
            }

            return null;
        },

        getResultKey(result, fallback) {
            const setting = result.setting || {};

            return this.getSettingID(result) ||
                setting.tune_id ||
                fallback;
        },

        getFolkwikiUrl(result) {
            const setting = result.setting || {};

            // Prefer a complete URL if one is included in the result.
            const directUrl =
                result.page_url ||
                result.pageUrl ||
                result.url ||
                setting.page_url ||
                setting.pageUrl ||
                setting.url;

            if (
                typeof directUrl === 'string' &&
                directUrl.trim()
            ) {
                return directUrl.trim();
            }

            // In these search results, setting_id is the Folkwiki page ID.
            const pageId =
                result.folkwikiPageId ||
                result.folkwiki_page_id ||
                result.pageId ||
                result.page_id ||
                result.setting_id ||
                result.settingID ||
                result.I ||
                result.i ||
                result.info ||
                setting.folkwikiPageId ||
                setting.folkwiki_page_id ||
                setting.pageId ||
                setting.page_id ||
                setting.setting_id ||
                setting.settingID ||
                setting.I ||
                setting.i ||
                setting.info;

            if (
                pageId != null &&
                /^\d+$/.test(String(pageId).trim())
            ) {
                return `http://www.folkwiki.se/Musik/${String(pageId).trim()}`;
            }

            console.warn(
                '[Folkwiki] Treffer enthält keine erkannte URL oder Seiten-ID:',
                result,
            );

            return null;
        },

        handleFolkwikiMessage(event) {
            const frame = this.$refs.folkwikiFrame;
            const fromExpectedFrame =
                !!frame && event.source === frame.contentWindow;

            // Log before validation so rejected messages are diagnosable too.
            console.log('[Folkwiki iframe] message received:', {
                origin: event.origin,
                expectedOrigin: FOLKWIKI_ORIGIN,
                fromExpectedFrame,
                type: event.data && event.data.type,
                data: event.data,
            });

            // Accept messages only from the expected Folkwiki iframe.
            if (event.origin !== FOLKWIKI_ORIGIN) {
                console.warn(
                    '[Folkwiki iframe] rejected message: unexpected origin',
                    event.origin,
                );
                return;
            }

            if (!fromExpectedFrame) {
                console.warn(
                    '[Folkwiki iframe] rejected message: source is not the Folkwiki iframe',
                );
                return;
            }

            const message = event.data;
            if (!message || typeof message !== 'object') {
                console.warn(
                    '[Folkwiki iframe] rejected message: invalid message data',
                );
                return;
            }

            if (
                message.type ===
                'folkwiki:ready-for-abctransposer-search'
            ) {
                this.folkwikiReady = true;

                console.log(
                    '[Folkwiki iframe] ready signal received; checking contour',
                );

                this.sendContourToFolkwiki();
                return;
            }

            // Folkwiki Results.vue may send its own results without a requestId.
            if (
                message.type === 'folkwiki:additional-results' &&
                Array.isArray(message.results)
            ) {
                this.folkwikiResults = message.results;
                this.folkwikiSearchError = '';

                console.log(
                    '[Folkwiki iframe] additional Folkwiki results received:',
                    message.results.length,
                );

                console.log(
                    '[Folkwiki] Treffer vollständig:',
                    JSON.stringify(message.results, null, 2),
                );
                return;
            }

            // Search responses must belong to the active request.
            if (message.requestId !== this.folkwikiRequestId) {
                console.warn(
                    '[Folkwiki iframe] ignored message with non-matching requestId:',
                    {
                        received: message.requestId,
                        expected: this.folkwikiRequestId,
                        type: message.type,
                    },
                );
                return;
            }

            if (
                message.type === 'abctransposer:results' &&
                Array.isArray(message.results)
            ) {
                this.folkwikiResults = message.results;
                this.folkwikiSearchError = '';

                console.log(
                    '[Folkwiki iframe] search results received:',
                    message.results.length,
                );

                console.log(
                    '[Folkwiki] Treffer vollständig:',
                    JSON.stringify(message.results, null, 2),
                );
                return;
            }

            if (message.type === 'abctransposer:error') {
                this.folkwikiSearchError =
                    message.error || 'Folkwiki contour search failed';

                console.error(
                    '[Folkwiki iframe] search failed:',
                    this.folkwikiSearchError,
                );
            }
        },

        sendContourToFolkwiki() {
            const contour =
                store.state.lastContour ||
                this.lastContour;

            console.log('[Folkwiki iframe] send check:', {
                ready: this.folkwikiReady,
                requestId: this.folkwikiRequestId,
                storeContour: store.state.lastContour,
                componentContour: this.lastContour,
                contourToSend: contour,
            });

            if (!this.folkwikiReady) {
                console.warn(
                    '[Folkwiki iframe] not sending: iframe is not ready',
                );
                return;
            }

            if (this.folkwikiRequestId) {
                console.warn(
                    '[Folkwiki iframe] not sending: a request was already sent',
                    this.folkwikiRequestId,
                );
                return;
            }

            if (typeof contour !== 'string' || !contour.trim()) {
                console.warn(
                    '[Folkwiki iframe] ready, but no contour is available. ' +
                    'Set store.state.lastContour before navigating to Results.',
                );
                return;
            }

            const frame = this.$refs.folkwikiFrame;
            if (!frame || !frame.contentWindow) {
                console.warn(
                    '[Folkwiki iframe] iframe window is not available yet.',
                );
                return;
            }

            this.folkwikiRequestId =
                `${Date.now()}-${Math.random().toString(36).slice(2)}`;

            const searchMessage = {
                type: 'abctransposer:search',
                requestId: this.folkwikiRequestId,
                contour: contour.trim(),
            };

            console.log(
                '[Folkwiki iframe] sending contour search:',
                searchMessage,
            );

            frame.contentWindow.postMessage(
                searchMessage,
                FOLKWIKI_ORIGIN,
            );
        },
    },
};
</script>

<style scoped>
.external-results {
    margin-top: 2rem;
}

.external-error {
    color: #b00020;
}

.hidden-search-frame {
    position: absolute;
    width: 1px;
    height: 1px;
    left: -10000px;
    border: 0;
}

.resultsTableWrapper {
    display: block;
    max-width: min(90vh, 90vw);
}

.resultsTable > a:nth-child(odd) {
    background: #efefef;
}
</style>
