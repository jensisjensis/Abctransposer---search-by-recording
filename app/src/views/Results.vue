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
                v-for="(result, index) in displayedResults"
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
            v-if="spillefolkResults.length || spillefolkSearchError"
            class="external-results"
        >
            <h2 class="my-2">
                Additional matches from
                <span class="external-source-name">Spillefolk</span>
            </h2>

            <p
                v-if="spillefolkSearchError"
                class="external-error"
            >
                {{ spillefolkSearchError }}
            </p>

            <v-list
                v-if="spillefolkResults.length"
                class="resultsTable"
            >
                <ResultRow
                    v-for="(result, index) in displayedSpillefolkResults"
                    :key="getResultKey(result, `spillefolk-${index}`)"
                    :setting="result.setting || {}"
                    :display-name="result.display_name || result.displayName || ''"
                    :aliases="result.aliases || []"
                    :setting-i-d="getSettingID(result)"
                    :score="result.score"
                    :external-url="getSpillefolkUrl(result)"
                />
            </v-list>
        </section>

        <section
            v-if="folkwikiResults.length || folkwikiSearchError"
            class="external-results"
        >
            <h2 class="my-2">
                Additional matches from
                <span class="external-source-name">Folkwiki</span>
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
                    v-for="(result, index) in displayedFolkwikiResults"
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

        <iframe
            ref="spillefolkFrame"
            title="Spillefolk contour search"
            src="https://jensisjensis.github.io/spillefolk-rec/"
            class="hidden-search-frame"
            tabindex="-1"
            aria-hidden="true"
        />
    </v-container>
</template>

<script>
import ResultRow from '@/components/ResultRow';
import store from '@/services/store';

const EXTERNAL_APP_ORIGIN = 'https://jensisjensis.github.io';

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

            spillefolkReady: false,
            spillefolkRequestId: null,
            spillefolkResults: [],
            spillefolkSearchError: '',
        };
    },

    computed: {
        displayedResults() {
            return this.lastResults.slice(0, 3);
        },

        displayedSpillefolkResults() {
            return this.spillefolkResults.slice(0, 3);
        },

        displayedFolkwikiResults() {
            return this.folkwikiResults.slice(0, 3);
        },
    },

    created() {
        // Listen before either iframe sends its ready message.
        window.addEventListener('message', this.handleExternalMessage);
    },

    beforeDestroy() {
        window.removeEventListener(
            'message',
            this.handleExternalMessage,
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

        getSpillefolkUrl(result) {
            const setting = result.setting || {};

            // Prefer a complete URL if one is included in the result.
            const directUrl =
                result.url ||
                result.page_url ||
                result.pageUrl ||
                setting.url ||
                setting.page_url ||
                setting.pageUrl;

            if (
                typeof directUrl === 'string' &&
                directUrl.trim()
            ) {
                return directUrl.trim();
            }

            // Spillefolk tune links use the tune/setting ID as the key.
            const tuneId =
                result.tune_id ||
                result.tuneId ||
                result.setting_id ||
                result.settingID ||
                setting.tune_id ||
                setting.tuneId ||
                setting.setting_id ||
                setting.settingID;

            if (tuneId != null && String(tuneId).trim()) {
                return (
                    'https://www.spillefolk.dk/nodesamling/visnode.php?key=' +
                    encodeURIComponent(String(tuneId).trim())
                );
            }

            console.warn(
                '[Spillefolk] Treffer enthält keine erkannte URL oder Tune-ID:',
                result,
            );

            return null;
        },

        handleExternalMessage(event) {
            if (event.origin !== EXTERNAL_APP_ORIGIN) {
                return;
            }

            const folkwikiFrame = this.$refs.folkwikiFrame;
            const spillefolkFrame = this.$refs.spillefolkFrame;

            let sourceName = null;

            if (
                folkwikiFrame &&
                event.source === folkwikiFrame.contentWindow
            ) {
                sourceName = 'folkwiki';
            } else if (
                spillefolkFrame &&
                event.source === spillefolkFrame.contentWindow
            ) {
                sourceName = 'spillefolk';
            }

            // Accept messages only from one of the two expected iframes.
            if (!sourceName) {
                console.warn(
                    '[External iframe] rejected message: source is not an expected iframe',
                );
                return;
            }

            const message = event.data;

            if (!message || typeof message !== 'object') {
                console.warn(
                    `[${sourceName}] rejected message: invalid message data`,
                );
                return;
            }

            console.log(`[${sourceName} iframe] message received:`, {
                origin: event.origin,
                type: message.type,
                data: message,
            });

            // Both apps currently use this ready-message type.
            // event.source above identifies which iframe sent it.
            if (
                message.type ===
                'folkwiki:ready-for-abctransposer-search'
            ) {
                if (sourceName === 'folkwiki') {
                    this.folkwikiReady = true;
                } else {
                    this.spillefolkReady = true;
                }

                console.log(
                    `[${sourceName} iframe] ready signal received; checking contour`,
                );

                this.sendContourToSource(sourceName);
                return;
            }

            // Preserve Folkwiki's optional legacy result message.
            // These results may arrive without a requestId.
            if (
                sourceName === 'folkwiki' &&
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

            const expectedRequestId = sourceName === 'folkwiki'
                ? this.folkwikiRequestId
                : this.spillefolkRequestId;

            // Ignore responses from old or unrelated requests.
            if (message.requestId !== expectedRequestId) {
                console.warn(
                    `[${sourceName} iframe] ignored message with non-matching requestId:`,
                    {
                        received: message.requestId,
                        expected: expectedRequestId,
                        type: message.type,
                    },
                );
                return;
            }

            if (
                message.type === 'abctransposer:results' &&
                Array.isArray(message.results)
            ) {
                if (sourceName === 'folkwiki') {
                    this.folkwikiResults = message.results;
                    this.folkwikiSearchError = '';
                } else {
                    this.spillefolkResults = message.results;
                    this.spillefolkSearchError = '';
                }

                console.log(
                    `[${sourceName} iframe] search results received:`,
                    message.results.length,
                );

                console.log(
                    `[${sourceName}] Treffer vollständig:`,
                    JSON.stringify(message.results, null, 2),
                );
                return;
            }

            if (message.type === 'abctransposer:error') {
                const errorMessage =
                    message.error ||
                    `${sourceName} contour search failed`;

                if (sourceName === 'folkwiki') {
                    this.folkwikiSearchError = errorMessage;
                } else {
                    this.spillefolkSearchError = errorMessage;
                }

                console.error(
                    `[${sourceName} iframe] search failed:`,
                    errorMessage,
                );
            }
        },

        sendContourToSource(sourceName) {
            const isFolkwiki = sourceName === 'folkwiki';

            const ready = isFolkwiki
                ? this.folkwikiReady
                : this.spillefolkReady;

            const requestId = isFolkwiki
                ? this.folkwikiRequestId
                : this.spillefolkRequestId;

            const contour =
                store.state.lastContour ||
                this.lastContour;

            console.log(`[${sourceName} iframe] send check:`, {
                ready,
                requestId,
                storeContour: store.state.lastContour,
                componentContour: this.lastContour,
                contourToSend: contour,
            });

            if (!ready) {
                console.warn(
                    `[${sourceName} iframe] not sending: iframe is not ready`,
                );
                return;
            }

            if (requestId) {
                console.warn(
                    `[${sourceName} iframe] not sending: a request was already sent`,
                    requestId,
                );
                return;
            }

            if (typeof contour !== 'string' || !contour.trim()) {
                console.warn(
                    `[${sourceName} iframe] ready, but no contour is available. ` +
                    'Set store.state.lastContour before navigating to Results.',
                );
                return;
            }

            const frame = isFolkwiki
                ? this.$refs.folkwikiFrame
                : this.$refs.spillefolkFrame;

            if (!frame || !frame.contentWindow) {
                console.warn(
                    `[${sourceName} iframe] iframe window is not available yet.`,
                );
                return;
            }

            const newRequestId =
                `${sourceName}-${Date.now()}-${Math.random().toString(36).slice(2)}`;

            if (isFolkwiki) {
                this.folkwikiRequestId = newRequestId;
                this.folkwikiResults = [];
                this.folkwikiSearchError = '';
            } else {
                this.spillefolkRequestId = newRequestId;
                this.spillefolkResults = [];
                this.spillefolkSearchError = '';
            }

            const searchMessage = {
                type: 'abctransposer:search',
                requestId: newRequestId,
                contour: contour.trim(),
            };

            console.log(
                `[${sourceName} iframe] sending contour search:`,
                searchMessage,
            );

            frame.contentWindow.postMessage(
                searchMessage,
                EXTERNAL_APP_ORIGIN,
            );
        },
    },
};
</script>

<style scoped>
.external-results {
    margin-top: 2rem;
}

.external-source-name {
    color: #d4135b;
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
