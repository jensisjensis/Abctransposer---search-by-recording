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
                :key="`local-${getResultKey(result, index)}-${index}`"
                :setting="result.setting || {}"
                :display-name="result.display_name || result.displayName || ''"
                :aliases="Array.isArray(result.aliases) ? result.aliases : []"
                :setting-i-d="getSettingID(result)"
                :score="result.score"
            />
        </v-list>

        <p v-else-if="lastSearchType === 'name'">
            No local name matches found for "{{ lastNameQuery }}".
        </p>

        <p v-else>
            Record audio to search the melody database.
        </p>

        <template v-for="source in partnerSources">
            <section
                v-if="getSourceResults(source.name).length || getSourceError(source.name)"
                :key="`${source.name}-results`"
                class="external-results"
            >
                <h2 class="my-2">
                    Additional matches from
                    <span class="external-source-name">
                        {{ source.label }}
                    </span>
                </h2>

                <p
                    v-if="getSourceError(source.name)"
                    class="external-error"
                >
                    {{ getSourceError(source.name) }}
                </p>

                <v-list
                    v-if="getSourceResults(source.name).length"
                    class="resultsTable"
                >
                    <ResultRow
                        v-for="(result, index) in getDisplayedSourceResults(source.name)"
                        :key="`${source.name}-${getResultKey(result, index)}-${index}`"
                        :setting="getExternalDisplaySetting(result, source.name)"
                        :display-name="result.display_name || result.displayName || ''"
                        :aliases="Array.isArray(result.aliases) ? result.aliases : []"
                        :setting-i-d="getExternalDisplaySettingID(result, source.name)"
                        :score="result.score"
                        :external-url="getExternalUrl(result, source.name)"
                        :source="source.name"
                    />
                </v-list>
            </section>
        </template>

        <iframe
            v-if="!isEmbedded"
            ref="folkwikiFrame"
            title="Folkwiki search"
            src="https://jensisjensis.github.io/folkwiki-rec/"
            class="hidden-search-frame"
            tabindex="-1"
            aria-hidden="true"
        />

        <iframe
            v-if="!isEmbedded"
            ref="spillefolkFrame"
            title="Spillefolk search"
            src="https://jensisjensis.github.io/spillefolk-rec/"
            class="hidden-search-frame"
            tabindex="-1"
            aria-hidden="true"
        />

        <iframe
            v-if="!isEmbedded"
            ref="akkerboomFrame"
            title="Akkerboom search"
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

const PARTNER_SOURCES = [
    {
        name: 'spillefolk',
        label: 'Spillefolk',
    },
    {
        name: 'folkwiki',
        label: 'Folkwiki',
    },
    {
        name: 'akkerboom',
        label: 'Akkerboom Spelmanslag',
    },
];

function isRecord(value) {
    return value !== null &&
        typeof value === 'object' &&
        !Array.isArray(value);
}

function firstNonEmpty(values) {
    return values.find(
        (value) =>
            (typeof value === 'string' ||
                typeof value === 'number') &&
            String(value).trim() !== '',
    );
}

function validResults(results) {
    return Array.isArray(results)
        ? results.filter(isRecord)
        : [];
}

export default {
    name: 'SearchesView',

    components: {
        ResultRow,
    },

    data() {
        return {
            lastResults: validResults(store.state.lastResults),
            lastContour: store.state.lastContour || null,
            lastSearchType: store.state.lastSearchType === 'name'
                ? 'name'
                : 'contour',
            lastNameQuery: typeof store.state.lastNameQuery === 'string'
                ? store.state.lastNameQuery
                : '',

            // Eingebettete Anwendungen erzeugen keine weiteren
            // Partner-iframes.
            isEmbedded: window.parent !== window,

            partnerSources: PARTNER_SOURCES,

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
            return this.lastSearchType === 'name'
                ? this.lastResults
                : this.lastResults.slice(0, 3);
        },
    },

    created() {
        // Listener vor der Erzeugung der iframes registrieren.
        window.addEventListener('message', this.handleExternalMessage);
    },

    beforeDestroy() {
        window.removeEventListener(
            'message',
            this.handleExternalMessage,
        );
    },

    methods: {
        getSourceResults(sourceName) {
            return this[`${sourceName}Results`] || [];
        },

        getSourceError(sourceName) {
            return this[`${sourceName}SearchError`] || '';
        },

        getDisplayedSourceResults(sourceName) {
            const results = this.getSourceResults(sourceName);

            // Keine UI-Begrenzung bei Titelsuchen.
            return this.lastSearchType === 'name'
                ? results
                : results.slice(0, 3);
        },

        getResultSetting(result) {
            return isRecord(result) && isRecord(result.setting)
                ? result.setting
                : {};
        },

        getSettingID(result) {
            if (!isRecord(result)) {
                return null;
            }

            const setting = this.getResultSetting(result);

            const settingID = firstNonEmpty([
                result.settingID,
                result.setting_id,
                setting.settingID,
                setting.setting_id,
                result.tune_id,
                result.tuneId,
                setting.tune_id,
                setting.tuneId,
            ]);

            return settingID !== undefined
                ? String(settingID).trim()
                : null;
        },

        getResultKey(result, fallback) {
            return this.getSettingID(result) || String(fallback);
        },

        getDirectExternalUrl(result) {
            if (!isRecord(result)) {
                return null;
            }

            const setting = this.getResultSetting(result);

            const candidates = [
                result.url,
                result.externalUrl,
                result.external_url,
                result.page_url,
                result.pageUrl,
                setting.url,
                setting.externalUrl,
                setting.external_url,
                setting.page_url,
                setting.pageUrl,
            ];

            for (const candidate of candidates) {
                if (
                    typeof candidate !== 'string' ||
                    !candidate.trim()
                ) {
                    continue;
                }

                try {
                    const parsedUrl = new URL(candidate.trim());

                    if (
                        parsedUrl.protocol === 'https:' ||
                        parsedUrl.protocol === 'http:'
                    ) {
                        return parsedUrl.href;
                    }
                } catch (error) {
                    // Nächsten Kandidaten prüfen.
                }
            }

            return null;
        },

        getFolkwikiUrl(result) {
            if (!isRecord(result)) {
                return null;
            }

            const directUrl = this.getDirectExternalUrl(result);

            if (directUrl) {
                return directUrl;
            }

            const setting = this.getResultSetting(result);

            const candidates = [
                result.folkwikiPageId,
                result.folkwiki_page_id,
                result.pageId,
                result.page_id,
                result.setting_id,
                result.settingID,
                result.I,
                result.i,
                result.info,
                setting.folkwikiPageId,
                setting.folkwiki_page_id,
                setting.pageId,
                setting.page_id,
                setting.setting_id,
                setting.settingID,
                setting.I,
                setting.i,
                setting.info,
            ];

            // Ein ungeeigneter früher Kandidat darf eine spätere,
            // gültige numerische Folkwiki-ID nicht verdecken.
            const pageId = candidates.find(
                (value) =>
                    (typeof value === 'string' ||
                        typeof value === 'number') &&
                    /^\d+$/.test(String(value).trim()),
            );

            return pageId !== undefined
                ? 'https://www.folkwiki.se/Musik/' +
                    encodeURIComponent(String(pageId).trim())
                : null;
        },

        getSpillefolkUrl(result) {
            if (!isRecord(result)) {
                return null;
            }

            const directUrl = this.getDirectExternalUrl(result);

            if (directUrl) {
                return directUrl;
            }

            const setting = this.getResultSetting(result);

            const tuneId = firstNonEmpty([
                result.tune_id,
                result.tuneId,
                result.setting_id,
                result.settingID,
                setting.tune_id,
                setting.tuneId,
                setting.setting_id,
                setting.settingID,
            ]);

            return tuneId !== undefined
                ? 'https://www.spillefolk.dk/nodesamling/visnode.php?key=' +
                    encodeURIComponent(String(tuneId).trim())
                : null;
        },

        getAkkerboomUrl(result) {
            // Akkerboom muss eine vollständige Treffer-URL liefern.
            return this.getDirectExternalUrl(result);
        },

        getExternalUrl(result, sourceName) {
            if (sourceName === 'folkwiki') {
                return this.getFolkwikiUrl(result);
            }

            if (sourceName === 'spillefolk') {
                return this.getSpillefolkUrl(result);
            }

            if (sourceName === 'akkerboom') {
                return this.getAkkerboomUrl(result);
            }

            return null;
        },

        getExternalDisplaySetting(result, sourceName) {
            const setting = {
                ...this.getResultSetting(result),
            };

            if (!this.getExternalUrl(result, sourceName)) {
                // Keine fremden IDs an eine lokale Linkermittlung
                // weiterreichen, wenn die externe URL fehlt.
                delete setting.tune_id;
                delete setting.tuneId;
                delete setting.settingID;
                delete setting.setting_id;
            }

            return setting;
        },

        getExternalDisplaySettingID(result, sourceName) {
            return this.getExternalUrl(result, sourceName)
                ? this.getSettingID(result)
                : null;
        },

        getSourceFrame(sourceName) {
            return this.$refs[`${sourceName}Frame`];
        },

        handleExternalMessage(event) {
            if (
                this.isEmbedded ||
                event.origin !== EXTERNAL_APP_ORIGIN
            ) {
                return;
            }

            // Die gemeinsame GitHub-Pages-Origin allein genügt nicht.
            const source = this.partnerSources.find((entry) => {
                const frame = this.getSourceFrame(entry.name);

                return frame &&
                    event.source === frame.contentWindow;
            });

            if (!source || !isRecord(event.data)) {
                return;
            }

            const message = event.data;
            const sourceName = source.name;

            const readyMessageTypes = [
                // Bestehendes gemeinsames Kontur-Protokoll.
                'folkwiki:ready-for-abctransposer-search',

                // Zusätzlich unterstützte quellenspezifische Signale.
                `${sourceName}:ready-for-abctransposer-search`,
                `${sourceName}:ready-for-search`,
            ];

            if (readyMessageTypes.includes(message.type)) {
                this[`${sourceName}Ready`] = true;
                this.sendSearchToSource(sourceName);
                return;
            }

            const expectedRequestId =
                this[`${sourceName}RequestId`];

            // Auch Legacy-Ergebnisse ohne passende requestId werden
            // nicht übernommen.
            if (
                !expectedRequestId ||
                message.requestId !== expectedRequestId
            ) {
                return;
            }

            const isNameSearch = this.lastSearchType === 'name';

            const expectedResultsType = isNameSearch
                ? `${sourceName}:name-results`
                : 'abctransposer:results';

            const expectedErrorType = isNameSearch
                ? `${sourceName}:name-error`
                : 'abctransposer:error';

            if (message.type === expectedResultsType) {
                if (!Array.isArray(message.results)) {
                    this[`${sourceName}Results`] = [];
                    this[`${sourceName}SearchError`] =
                        `${source.label} returned an invalid results format`;
                    return;
                }

                this[`${sourceName}Results`] =
                    validResults(message.results);

                this[`${sourceName}SearchError`] = '';
                return;
            }

            if (message.type === expectedErrorType) {
                this[`${sourceName}Results`] = [];
                this[`${sourceName}SearchError`] =
                    typeof message.error === 'string' &&
                    message.error.trim()
                        ? message.error.trim()
                        : `${source.label} search failed`;
            }
        },

        sendSearchToSource(sourceName) {
            const source = this.partnerSources.find(
                (entry) => entry.name === sourceName,
            );

            if (!source || this.isEmbedded) {
                return;
            }

            const ready = this[`${sourceName}Ready`];
            const requestId = this[`${sourceName}RequestId`];

            // Mehrere kompatible Ready-Signale dürfen nicht mehrere
            // Suchanfragen auslösen. Die ID bleibt auch nach einer
            // Antwort als Kennung dieser Suche erhalten.
            if (!ready || requestId) {
                return;
            }

            const isNameSearch = this.lastSearchType === 'name';

            const query = isNameSearch
                ? this.lastNameQuery
                : this.lastContour;

            if (typeof query !== 'string' || !query.trim()) {
                console.warn(
                    `[Abctransposer → ${sourceName}] Suchwert fehlt.`,
                    {
                        searchType: this.lastSearchType,
                    },
                );
                return;
            }

            const frame = this.getSourceFrame(sourceName);

            if (!frame || !frame.contentWindow) {
                return;
            }

            const newRequestId =
                `${sourceName}-${Date.now()}-${Math.random().toString(36).slice(2)}`;

            this[`${sourceName}RequestId`] = newRequestId;
            this[`${sourceName}Results`] = [];
            this[`${sourceName}SearchError`] = '';

            const message = isNameSearch
                ? {
                    // Historischer Protokollname der Titelsuche.
                    // Die tatsächliche Quelle wird separat geprüft.
                    type: 'akkerboom:name-search',
                    requestId: newRequestId,
                    query: query.trim(),
                }
                : {
                    type: 'abctransposer:search',
                    requestId: newRequestId,
                    contour: query.trim(),
                };

            frame.contentWindow.postMessage(
                message,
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
