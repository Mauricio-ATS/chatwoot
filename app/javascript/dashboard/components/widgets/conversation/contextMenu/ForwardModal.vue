<template>
  <woot-modal
    modal-type="right-aligned"
    show
    :on-close="onClose"
  >
    <div class="forward-message flex flex-col h-full bg-white dark:bg-slate-900">
      <woot-modal-header
        :title="$t('FORWARD_MESSAGE.TITLE')"
        :description="$t('FORWARD_MESSAGE.DESCRIPTION')"
      />

      <div class="flex-1 flex flex-col min-h-0 px-6 py-4">
        <!-- Search Field -->
        <div class="mb-4">
          <label class="block mb-1 text-xs font-medium text-slate-700 dark:text-slate-200">
            {{ $t('FORWARD_MESSAGE.SEARCH_LABEL') }}
          </label>
          <input
            v-model="searchQuery"
            type="search"
            class="w-full rounded-md border-slate-200 dark:border-slate-700 dark:bg-slate-800"
            :placeholder="$t('FORWARD_MESSAGE.SEARCH_PLACEHOLDER')"
            @input="onInputSearch"
          />
        </div>

        <!-- List of Contacts -->
        <div
          ref="contactListContainer"
          class="flex-1 min-h-0 overflow-y-auto border border-slate-100 dark:border-slate-800 rounded-md divide-y divide-slate-100 dark:divide-slate-800"
          @scroll="handleScroll"
        >
          <div
            v-for="contact in localContacts"
            :key="contact.id"
            class="flex items-center justify-between p-3 hover:bg-slate-50 dark:hover:bg-slate-800/50 cursor-pointer"
            @click="toggleContactSelection(contact.id)"
          >
            <div class="flex items-center gap-3 min-w-0 flex-1">
              <input
                type="checkbox"
                class="rounded border-slate-300 text-woot-500 focus:ring-woot-500"
                :value="contact.id"
                :checked="selectedContactIds.includes(contact.id)"
                @click.stop
                @change="toggleContactSelection(contact.id)"
              />

              <div class="w-9 h-9 rounded-full overflow-hidden bg-slate-100 flex-shrink-0 flex items-center justify-center">
                <img
                  v-if="contact.thumbnail"
                  :src="contact.thumbnail"
                  :alt="contact.name"
                  class="w-full h-full object-cover"
                />
                <span v-else class="text-sm font-medium text-slate-600">
                  {{ contact.name ? contact.name.charAt(0).toUpperCase() : '?' }}
                </span>
              </div>

              <div class="min-w-0 flex-1">
                <p class="text-sm font-medium text-slate-800 dark:text-slate-100 truncate">
                  {{ contact.name }}
                </p>
                <p class="text-xs text-slate-500 dark:text-slate-400 truncate">
                  {{ contact.phone_number || contact.email || '-' }}
                </p>
              </div>
            </div>

            <div class="text-xs text-slate-400 whitespace-nowrap ml-2">
              <time-ago
                :last-activity-timestamp="contact.last_activity_at"
                :created-at-timestamp="contact.created_at"
              />
            </div>
          </div>

          <div
            v-if="showEmptyState"
            class="p-8 text-center text-sm text-slate-500"
          >
            {{ $t('FORWARD_MESSAGE.EMPTY_STATE') }}
          </div>
        </div>

        <!-- Include Header Option -->
        <div class="mt-4 flex items-center gap-2">
          <input
            id="includeHeader"
            v-model="includeHeader"
            type="checkbox"
            class="rounded border-slate-300 text-woot-500 focus:ring-woot-500 cursor-pointer"
          />
          <label for="includeHeader" class="text-xs text-slate-700 dark:text-slate-200 cursor-pointer select-none">
            {{ $t('FORWARD_MESSAGE.INCLUDEHEADER') }}
          </label>
        </div>
      </div>

      <!-- Footer -->
      <div class="flex justify-end gap-2 px-6 py-4 border-t border-slate-100 dark:border-slate-800">
        <button
          type="button"
          class="button clear secondary"
          @click="onClose"
        >
          {{ $t('FORWARD_MESSAGE.CANCEL') }}
        </button>

        <button
          type="button"
          class="button success"
          :class="{ loading: isSubmitting }"
          :disabled="!selectedContactIds.length || isSubmitting"
          @click="onSubmit"
        >
          {{ $t('FORWARD_MESSAGE.SUBMIT') }}
        </button>
      </div>
    </div>
  </woot-modal>
</template>

<script>
import ContactApi from 'dashboard/api/contacts';
import { debounce } from '@chatwoot/utils';
import { useAlert } from 'dashboard/composables';
import UserAvatarWithName from 'dashboard/components/widgets/UserAvatarWithName.vue';
import TimeAgo from 'dashboard/components/ui/TimeAgo.vue';

export default {
  name: 'ForwardMessageModal',
  components: {
    UserAvatarWithName,
    TimeAgo,
  },
  props: {
    message: {
      type: Object,
      required: true,
    },
  },

  data() {
    return {
      searchQuery: '',
      selectedContactIds: [],
      currentPage: 1,
      isSubmitting: false,
      includeHeader: true,
      localContacts: [],
      isFetching: false,
      hasMorePages: false,
    };
  },

  computed: {
    showEmptyState() {
      return !this.isFetching && this.localContacts.length === 0;
    },
  },

  mounted() {
    this.fetchContacts(1);
  },

  methods: {
    onClose() {
      this.$emit('close');
    },

    toggleContactSelection(contactId) {
      if (this.selectedContactIds.includes(contactId)) {
        this.selectedContactIds = this.selectedContactIds.filter(id => id !== contactId);
      } else {
        this.selectedContactIds.push(contactId);
      }
    },

    async fetchContacts(page = 1) {
      if (this.isFetching) return;

      this.isFetching = true;
      this.currentPage = page;

      let cleanQuery = this.searchQuery.trim();
      if (cleanQuery.startsWith('+')) {
        cleanQuery = cleanQuery.substring(1);
      }

      try {
        let response;

        if (cleanQuery) {
          response = await ContactApi.search(cleanQuery, page);
        } else {
          response = await ContactApi.get(
            this.currentPage,
            '-last_activity_at'
          );
        }

        const data = response.data;
        const payload = Array.isArray(data.payload) ? data.payload : [];
        const meta = data.meta || {};

        if (page === 1) {
          this.localContacts = payload;
        } else {
          this.localContacts = [...this.localContacts, ...payload];
        }

        this.hasMorePages = Boolean(meta.has_more);
      } catch (error) {
        console.error('Erro ao carregar contatos:', error);
        useAlert(this.$t('FORWARD_MESSAGE.ERROR'));
      } finally {
        this.isFetching = false;
      }
    },

    onInputSearch: debounce(function() {
      this.fetchContacts(1);
    }, 300),

    handleScroll() {
      const container = this.$refs.contactListContainer;
      if (!container) return;

      const isAtBottom = container.scrollTop + container.clientHeight >= container.scrollHeight - 20;

      if (isAtBottom && this.hasMorePages && !this.isFetching) {
        this.fetchContacts(this.currentPage + 1);
      }
    },

    async onSubmit() {
      if (!this.selectedContactIds.length || this.isSubmitting) return;

      this.isSubmitting = true;

      try {
        await this.$store.dispatch('forwardMessage', {
          conversationId: this.message.conversation_id,
          messageId: this.message.id,
          contactIds: this.selectedContactIds,
          includeHeader: Boolean(this.includeHeader),
        });

        useAlert(this.$t('FORWARD_MESSAGE.SUCCESS'));
        this.onClose();
      } catch (error) {
        useAlert(this.$t('FORWARD_MESSAGE.ERROR'));
      } finally {
        this.isSubmitting = false;
      }
    }
  },
};
</script>