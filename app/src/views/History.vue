<template>
    <v-container class="viewContainerWrapper">
        <h1 class="my-2">
            History
        </h1>

        <v-list class="resultsTable">
            <HistoryRow
                v-for="historyRow in historyRowsProps"
                :key="`${historyRow.timestamp}`"
                :name="historyRow.name"
                :aliases="historyRow.aliases"
                :descriptor="historyRow.descriptor"
                :timestamp="historyRow.timestamp"
                :url="historyRow.url"
            />
        </v-list>
    </v-container>
</template>

<script>
import eventBus from '@/eventBus';
import store from '@/services/store';
import HistoryRow from '@/components/HistoryRow';
import utils from '@/js/utils';
import { tuneUrl } from '@/js/tuneUrl';

export default {
    name: 'HistoryView',

    components: {
        HistoryRow,
    },

    data() {
        return {
            historyItems: [],
            historyRowsProps: [],
        };
    },

    created() {
        eventBus.$emit('parentViewActivated');

        store.getHistoryItems().then((historyItems) => {
            this.historyItems = historyItems.filter(
                historyItem =>
                    historyItem.result &&
                    !historyItem.result.contour,
            );

            this.historyRowsProps = this.historyItems.map(
                (historyItem) => {
                    const result = historyItem.result || {};
                    const setting = result.setting || {};

                    // Prefer the URL explicitly saved by ResultRow.
                    const directUrl =
                        result.url ||
                        result.page_url ||
                        result.pageUrl ||
                        setting.url ||
                        setting.page_url ||
                        setting.pageUrl;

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

                    const folkwikiUrl =
                        pageId != null &&
                        /^\d+$/.test(String(pageId).trim())
                            ? `http://www.folkwiki.se/Musik/${String(pageId).trim()}`
                            : '';

                    const url =
                        (
                            typeof directUrl === 'string' &&
                            directUrl.trim()
                        ) ||
                        folkwikiUrl ||
                        tuneUrl(setting) ||
                        '';

                    const displayName =
                        result.display_name ||
                        result.displayName ||
                        result.name ||
                        setting.display_name ||
                        setting.displayName ||
                        '';

                    const aliases = Array.isArray(result.aliases)
                        ? result.aliases.map(alias =>
                            utils.parseDisplayableName(alias)
                        )
                        : [];

                    return {
                        name: utils.parseDisplayableName(displayName),
                        aliases,
                        descriptor:
                            utils.parseDisplayableDescription(setting),
                        timestamp: historyItem.timestamp,
                        url,
                    };
                },
            );
        });
    },
};
</script>

<style scoped>
</style>
