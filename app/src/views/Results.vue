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
                :aliases="Array.isArray(result.aliases) ? result.aliases : []"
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
                    :aliases="Array.isArray(result.aliases) ? result.aliases : []"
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
                    :aliases="Array.isArray(result.aliases) ? result.aliases : []"
                    :setting-i-d="getSettingID(result)"
                    :score="result.score"
                    :external-url="getFolkwikiUrl(result)"
                />
            </v-list>
        </section>

        <section
            v-if="akkerboomResults.length || akkerboomSearchError"
            class="external-results"
        >
            <h2 class="my-2">
                Additional matches from
                <span class="external-source-name">Akkerboom Spelmanslag</span>
            </h2>

            <p
                v-if="akkerboomSearchError"
                class="external-error"
            >
                {{ akkerboomSearchError }}
            </p>

            <v-list
                v-if="akkerboomResults.length"
                class="resultsTable"
            >
                <ResultRow
                    v-for="(result, index) in displayedAkkerboomResults"
                    :key="getResultKey(result, `akkerboom-${index}`)"
                    :setting="getAkkerboomDisplaySetting(result)"
                    :display-name="result.display_name || result.displayName || ''"
                    :aliases="Array.isArray(result.aliases) ? result.aliases : []"
                    :setting-i-d="getAkkerboomDisplaySettingID(result)"
                    :score="result.score"
                    :external-url="getAkkerboomUrl(result)"
                    source="akkerboom"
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

        <iframe
            ref="akkerboomFrame"
            title="Akkerboom contour search"
            src="https://jensisjensis.github.io/akkerboom-rec/"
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
            lastResults: Array.isArray(store.state.lastResults)
                ? store.state.lastResults
                : [],
            lastContour: store.state.lastContour || null,

            folkwikiReady: false,
            folkwikiRequestId: null,
            folkwikiResults: [],
            folkwikiSearchError: '',

            spillefolkReady: false,
            spillefolkRequestId: null,
            spillefolkResults: [],
            spillefolkSearchError: '',

            akkerboomReady: false,
            akkerboomRequestId: null,
            akkerboomResults: [],
            akkerboomSearchError: '',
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

        displayedAkkerboomResults() {
            return this.akkerboomResults.slice(0, 3);
        },
    },

    created() {
        // Listener vor den Ready-Nachrichten der iframes registrieren.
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
            if (!result || typeof result !== 'object') {
                return null;
            }

            if (result.settingID != null) {
                return String(result.settingID);
            }

            if (result.setting_id != null) {
                return String(result.setting_id);
            }

            const setting = result.setting || {};

            if (setting.tune_id != null) {
                return String(setting.tune_id);
            }

            return null;
        },

        getResultKey(result, fallback) {
            const setting = result && result.setting
                ? result.setting
                : {};

            return this.getSettingID(result) ||
                setting.tune_id ||
                fallback;
        },

        getFolkwikiUrl(result) {
            const setting = result.setting || {};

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

        getAkkerboomUrl(result) {
            if (!result || typeof result !== 'object') {
                return null;
            }

            const setting = result.setting || {};
            const directUrl =
                result.url ||
                result.externalUrl ||
                result.external_url ||
                setting.url ||
                setting.externalUrl ||
                setting.external_url;

            if (
                typeof directUrl !== 'string' ||
                !directUrl.trim()
            ) {
                return null;
            }

            try {
                const parsedUrl = new URL(directUrl.trim());

                if (
                    parsedUrl.protocol === 'https:' ||
                    parsedUrl.protocol === 'http:'
                ) {
                    return parsedUrl.href;
                }
            } catch (error) {
                console.warn(
                    '[Akkerboom] Treffer enthält eine ungültige URL:',
                    directUrl,
                );
            }

            return null;
        },

        getAkkerboomDisplaySetting(result) {
            const setting = {
                ...((result && result.setting) || {}),
            };

            // Ohne externe URL keine fremde ID als lokale Tune-ID nutzen.
            if (!this.getAkkerboomUrl(result)) {
                delete setting.tune_id;
            }

            return setting;
        },

        getAkkerboomDisplaySettingID(result) {
            // Akkerboom-IDs nicht als lokale Abctransposer-IDs interpretieren.
            return this.getAkkerboomUrl(result)
                ? this.getSettingID(result)
                : null;
        },

        handleExternalMessage(event) {
            if (event.origin !== EXTERNAL_APP_ORIGIN) {
                return;
            }

            const sources = [
                {
                    name: 'folkwiki',
                    frame: this.$refs.folkwikiFrame,
                },
                {
                    name: 'spillefolk',
                    frame: this.$refs.spillefolkFrame,
                },
                {
                    name: 'akkerboom',
                    frame: this.$refs.akkerboomFrame,
                },
            ];

            const source = sources.find(
                (entry) =>
                    entry.frame &&
                    event.source === entry.frame.contentWindow,
            );

            // Die Origin allein genügt nicht: Das konkrete iframe muss stimmen.
            if (!source) {
                return;
            }

            const message = event.data;

            if (!message || typeof message !== 'object') {
                return;
            }

            // Alle drei Apps verwenden derzeit denselben Ready-Typ;
            // event.source identifiziert, welches iframe bereit ist.
            if (
                message.type ===
                'folkwiki:ready-for-abctransposer-search'
            ) {
                if (source.name === 'folkwiki') {
                    this.folkwikiReady = true;
                } else if (source.name === 'spillefolk') {
                    this.spillefolkReady = true;
                } else {
                    this.akkerboomReady = true;
                }

                this.sendContourToSource(source.name);
                return;
            }

            // Bestehende optionale Folkwiki-Legacy-Nachricht beibehalten.
            if (
                source.name === 'folkwiki' &&
                message.type === 'folkwiki:additional-results' &&
                Array.isArray(message.results)
            ) {
                this.folkwikiResults = message.results;
                this.folkwikiSearchError = '';
                return;
            }

            const expectedRequestId =
                source.name === 'folkwiki'
                    ? this.folkwikiRequestId
                    : source.name === 'spillefolk'
                        ? this.spillefolkRequestId
                        : this.akkerboomRequestId;

            // Antworten ohne aktuelle Anfrage-ID oder von älteren Anfragen
            // nicht übernehmen.
            if (!expectedRequestId) {
                return;
            }

            if (message.requestId !== expectedRequestId) {
                return;
            }

            if (
                message.type === 'abctransposer:results' &&
                Array.isArray(message.results)
            ) {
                if (source.name === 'folkwiki') {
                    this.folkwikiResults = message.results;
                    this.folkwikiSearchError = '';
                } else if (source.name === 'spillefolk') {
                    this.spillefolkResults = message.results;
                    this.spillefolkSearchError = '';
                } else {
                    this.akkerboomResults = message.results;
                    this.akkerboomSearchError = '';
                }

                return;
            }

            if (message.type === 'abctransposer:error') {
                const errorMessage =
                    message.error ||
                    `${source.name} contour search failed`;

                if (source.name === 'folkwiki') {
                    this.folkwikiSearchError = errorMessage;
                } else if (source.name === 'spillefolk') {
                    this.spillefolkSearchError = errorMessage;
                } else {
                    this.akkerboomSearchError = errorMessage;
                }
            }
        },

        sendContourToSource(sourceName) {
            const ready =
                sourceName === 'folkwiki'
                    ? this.folkwikiReady
                    : sourceName === 'spillefolk'
                        ? this.spillefolkReady
                        : this.akkerboomReady;

            const requestId =
                sourceName === 'folkwiki'
                    ? this.folkwikiRequestId
                    : sourceName === 'spillefolk'
                        ? this.spillefolkRequestId
                        : this.akkerboomRequestId;

            const contour =
                store.state.lastContour ||
                this.lastContour;

            if (!ready || requestId) {
                return;
            }

            if (typeof contour !== 'string' || !contour.trim()) {
                console.warn(
                    `[${sourceName}] iframe is ready, but no contour is available`,
                );
                return;
            }

            const frame =
                sourceName === 'folkwiki'
                    ? this.$refs.folkwikiFrame
                    : sourceName === 'spillefolk'
                        ? this.$refs.spillefolkFrame
                        : this.$refs.akkerboomFrame;

            if (!frame || !frame.contentWindow) {
                return;
            }

            const newRequestId =
                `${sourceName}-${Date.now()}-${Math.random().toString(36).slice(2)}`;

            if (sourceName === 'folkwiki') {
                this.folkwikiRequestId = newRequestId;
                this.folkwikiResults = [];
                this.folkwikiSearchError = '';
            } else if (sourceName === 'spillefolk') {
                this.spillefolkRequestId = newRequestId;
                this.spillefolkResults = [];
                this.spillefolkSearchError = '';
            } else {
                this.akkerboomRequestId = newRequestId;
                this.akkerboomResults = [];
                this.akkerboomSearchError = '';
            }

            frame.contentWindow.postMessage(
                {
                    type: 'abctransposer:search',
                    requestId: newRequestId,
                    contour: contour.trim(),
                },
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
