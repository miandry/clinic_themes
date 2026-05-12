<template>
  <main class="px-4 md:px-6 py-8 max-w-7xl mx-auto">

    <!-- Header -->
    <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between mb-8 gap-4">
      <div>
        <h1 class="text-3xl font-bold text-gray-900 mb-1">Catalogue Articles</h1>
        <p class="text-gray-500 text-sm">Gérez les produits du catalogue médicament</p>
      </div>
      <button @click="openAdd"
        class="inline-flex items-center gap-2 px-5 py-2.5 bg-primary text-white rounded-lg font-medium text-sm hover:bg-primary/90 transition-colors whitespace-nowrap self-start lg:self-auto">
        <i class="ri-add-line text-base"></i>
        Ajouter un article
      </button>
    </div>

    <!-- Filters bar -->
    <div class="bg-white rounded-xl border border-gray-200 shadow-sm p-4 mb-6 flex flex-col md:flex-row gap-3">
      <!-- Search -->
      <div class="relative flex-1">
        <i class="ri-search-line absolute left-3 top-1/2 -translate-y-1/2 text-gray-400"></i>
        <input
          type="text"
          v-model="searchKeyword"
          @input="handleSearch"
          placeholder="Rechercher un article..."
          class="w-full pl-9 pr-4 py-2.5 border border-gray-200 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent">
      </div>
      <!-- Category filter -->
      <select v-model="selectedCategory" @change="handleCategoryFilter"
        class="px-3 py-2.5 border border-gray-200 rounded-lg text-sm text-gray-700 bg-white focus:outline-none focus:ring-2 focus:ring-primary min-w-[180px]">
        <option value="">Toutes catégories</option>
        <option v-for="cat in categories" :key="cat.tid" :value="cat.tid">{{ cat.name }}</option>
      </select>
      <!-- Pack filter -->
      <select v-model="selectedPack" @change="handlePackFilter"
        class="px-3 py-2.5 border border-gray-200 rounded-lg text-sm text-gray-700 bg-white focus:outline-none focus:ring-2 focus:ring-primary min-w-[160px]">
        <option value="">Tous types pack</option>
        <option v-for="pack in packs" :key="pack.tid" :value="pack.tid">{{ pack.name }}</option>
      </select>
      <!-- Reset -->
      <button v-if="hasFilter" @click="resetFilters"
        class="inline-flex items-center gap-1 px-3 py-2.5 border border-gray-200 rounded-lg text-sm text-gray-500 hover:bg-gray-50 transition-colors whitespace-nowrap">
        <i class="ri-close-line"></i> Réinitialiser
      </button>
    </div>

    <!-- Table card -->
    <div class="bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden">

      <!-- Loading state -->
      <div v-if="loading" class="flex items-center justify-center py-16">
        <div class="w-8 h-8 border-4 border-gray-200 border-t-primary rounded-full animate-spin"></div>
        <span class="ml-3 text-gray-500 text-sm">Chargement...</span>
      </div>

      <!-- Empty state -->
      <div v-else-if="!articleStore.articles.rows.length" class="flex flex-col items-center justify-center py-16">
        <i class="ri-medicine-bottle-line text-5xl text-gray-300 mb-3"></i>
        <p class="text-gray-500 font-medium">Aucun article trouvé</p>
        <p class="text-gray-400 text-sm mt-1">Essayez de modifier vos filtres ou ajoutez un article.</p>
      </div>

      <!-- Table -->
      <div v-else class="overflow-x-auto">
        <table class="w-full">
          <thead class="bg-gray-50 border-b border-gray-200">
            <tr>
              <th class="px-4 py-3 text-left text-xs font-semibold text-gray-500 uppercase tracking-wider">Article</th>
              <th class="px-4 py-3 text-left text-xs font-semibold text-gray-500 uppercase tracking-wider hidden md:table-cell">Type pack</th>
              <th class="px-4 py-3 text-left text-xs font-semibold text-gray-500 uppercase tracking-wider hidden lg:table-cell">Catégorie</th>
              <th class="px-4 py-3 text-center text-xs font-semibold text-gray-500 uppercase tracking-wider hidden md:table-cell">Nbr/pack</th>
              <th class="px-4 py-3 text-right text-xs font-semibold text-gray-500 uppercase tracking-wider">Prix (Ar)</th>
              <th class="px-4 py-3 text-center text-xs font-semibold text-gray-500 uppercase tracking-wider">Stock</th>
              <th class="px-4 py-3 text-left text-xs font-semibold text-gray-500 uppercase tracking-wider hidden lg:table-cell">Ajouté le</th>
              <th class="px-4 py-3 text-center text-xs font-semibold text-gray-500 uppercase tracking-wider">Actions</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-gray-100">
            <tr v-for="article in articleStore.articles.rows" :key="article.nid"
              class="hover:bg-gray-50 transition-colors">

              <!-- Article name -->
              <td class="px-4 py-3">
                <div class="flex items-center gap-3">
                  <div class="w-9 h-9 bg-blue-100 rounded-lg flex items-center justify-center flex-shrink-0">
                    <i class="ri-medicine-bottle-line text-blue-600"></i>
                  </div>
                  <div>
                    <p class="text-sm font-medium text-gray-900 leading-tight">{{ article.title }}</p>
                    <p class="text-xs text-gray-400 mt-0.5">#{{ article.nid }}</p>
                  </div>
                </div>
              </td>

              <!-- Type pack -->
              <td class="px-4 py-3 hidden md:table-cell">
                <span v-if="article.field_type_pack?.title"
                  class="inline-flex items-center px-2 py-0.5 rounded-full text-xs font-medium bg-indigo-50 text-indigo-700">
                  {{ article.field_type_pack.title }}
                </span>
                <span v-else class="text-xs text-gray-400">—</span>
              </td>

              <!-- Catégorie -->
              <td class="px-4 py-3 hidden lg:table-cell">
                <span v-if="article.field_categorie?.title ?? article.field_categorie?.name"
                  class="text-xs text-gray-600">
                  {{ article.field_categorie?.title ?? article.field_categorie?.name }}
                </span>
                <span v-else class="text-xs text-gray-400">—</span>
              </td>

              <!-- Nbr/pack -->
              <td class="px-4 py-3 text-center hidden md:table-cell">
                <span class="text-sm text-gray-700">{{ article.field_nombre_par_unite ?? '—' }}</span>
              </td>

              <!-- Prix -->
              <td class="px-4 py-3 text-right">
                <span class="text-sm font-medium text-gray-900">
                  {{ formatNumber(article.field_prix_unitaire) }}
                </span>
              </td>

              <!-- Stock badge -->
              <td class="px-4 py-3 text-center">
                <span :class="stockBadgeClass(article.field_quantite_stock)"
                  class="inline-flex items-center justify-center px-2.5 py-0.5 rounded-full text-xs font-semibold min-w-[2.5rem]">
                  {{ article.field_quantite_stock ?? 0 }}
                </span>
              </td>

              <!-- Date -->
              <td class="px-4 py-3 hidden lg:table-cell">
                <span class="text-xs text-gray-500">{{ formatDate(article.created) }}</span>
              </td>

              <!-- Actions -->
              <td class="px-4 py-3 text-center">
                <div class="inline-flex items-center gap-1.5">
                  <button @click="openView(article)"
                    class="inline-flex items-center gap-1 px-3 py-1.5 text-xs font-medium text-gray-600 bg-gray-100 rounded-lg hover:bg-gray-200 transition-colors">
                    <i class="ri-eye-line"></i>
                    Voir
                  </button>
                  <button @click="openEdit(article)"
                    class="inline-flex items-center gap-1 px-3 py-1.5 text-xs font-medium text-blue-700 bg-blue-50 rounded-lg hover:bg-blue-100 transition-colors">
                    <i class="ri-edit-line"></i>
                    Modifier
                  </button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- Pagination -->
      <div v-if="totalPages > 1 || articleStore.articles.total > 0"
        class="px-4 py-3 border-t border-gray-100 flex items-center justify-between bg-gray-50">
        <span class="text-xs text-gray-500">{{ paginationLabel }}</span>
        <div class="flex items-center gap-1">
          <button @click="prevPage" :disabled="currentPage === 0"
            class="px-2.5 py-1.5 rounded border border-gray-200 text-xs text-gray-600 disabled:opacity-40 disabled:cursor-not-allowed hover:bg-white transition-colors">
            <i class="ri-arrow-left-s-line"></i>
          </button>
          <button v-for="p in visiblePages" :key="p" @click="goToPage(p - 1)"
            :class="p - 1 === currentPage ? 'bg-primary text-white border-primary' : 'bg-white text-gray-600 border-gray-200 hover:bg-gray-50'"
            class="px-2.5 py-1.5 rounded border text-xs transition-colors">
            {{ p }}
          </button>
          <button @click="nextPage" :disabled="currentPage >= totalPages - 1"
            class="px-2.5 py-1.5 rounded border border-gray-200 text-xs text-gray-600 disabled:opacity-40 disabled:cursor-not-allowed hover:bg-white transition-colors">
            <i class="ri-arrow-right-s-line"></i>
          </button>
        </div>
      </div>
    </div>

    <!-- Add / Edit modal -->
    <Teleport to="body">
      <div v-if="showModal"
        class="fixed inset-0 bg-black/60 flex items-center justify-center z-[9999] px-4"
        @click.self="showModal = false">
        <SaveArticle
          :article="articleToEdit"
          :categories="categories"
          @closeArticleModal="showModal = false"
          @articleSaved="onSaved" />
      </div>
    </Teleport>

    <!-- View drawer -->
    <Teleport to="body">
      <!-- Backdrop -->
      <transition name="fade">
        <div v-if="showDrawer" class="fixed inset-0 bg-black/40 z-[9990]" @click="showDrawer = false" />
      </transition>
      <!-- Drawer panel -->
      <transition name="slide">
        <div v-if="showDrawer"
          class="fixed top-0 right-0 h-full w-full max-w-md bg-white shadow-2xl z-[9991] flex flex-col overflow-hidden">

          <!-- Drawer header -->
          <div class="flex items-center justify-between px-5 py-4 border-b border-gray-100">
            <div class="flex items-center gap-3">
              <div class="w-9 h-9 bg-blue-100 rounded-lg flex items-center justify-center">
                <i class="ri-medicine-bottle-line text-blue-600 text-lg"></i>
              </div>
              <div>
                <h2 class="text-sm font-bold text-gray-900 leading-tight">{{ viewArticle?.title }}</h2>
                <p class="text-xs text-gray-400">#{{ viewArticle?.nid }}</p>
              </div>
            </div>
            <button @click="showDrawer = false"
              class="p-1.5 rounded-lg text-gray-400 hover:bg-gray-100 hover:text-gray-600 transition-colors">
              <i class="ri-close-line text-lg"></i>
            </button>
          </div>

          <!-- Drawer body -->
          <div class="flex-1 overflow-y-auto p-5 space-y-4">

            <!-- Stock status banner -->
            <div :class="stockBannerClass(viewArticle?.field_quantite_stock)"
              class="flex items-center justify-between rounded-xl px-4 py-3">
              <span class="text-sm font-medium">Stock actuel</span>
              <span class="text-2xl font-bold">{{ viewArticle?.field_quantite_stock ?? 0 }}</span>
            </div>

            <!-- Key info grid -->
            <div class="grid grid-cols-2 gap-3">
              <div class="bg-gray-50 rounded-xl p-3">
                <p class="text-xs text-gray-500 mb-0.5">Prix unitaire</p>
                <p class="text-sm font-semibold text-gray-900">{{ formatNumber(viewArticle?.field_prix_unitaire) }} Ar</p>
              </div>
              <div class="bg-gray-50 rounded-xl p-3">
                <p class="text-xs text-gray-500 mb-0.5">Unités par pack</p>
                <p class="text-sm font-semibold text-gray-900">{{ viewArticle?.field_nombre_par_unite ?? '—' }}</p>
              </div>
              <div class="bg-gray-50 rounded-xl p-3">
                <p class="text-xs text-gray-500 mb-0.5">Type pack</p>
                <p class="text-sm font-semibold text-gray-900">{{ viewArticle?.field_type_pack?.title || '—' }}</p>
              </div>
              <div class="bg-gray-50 rounded-xl p-3">
                <p class="text-xs text-gray-500 mb-0.5">Catégorie</p>
                <p class="text-sm font-semibold text-gray-900">
                  {{ viewArticle?.field_categorie?.title ?? viewArticle?.field_categorie?.name ?? '—' }}
                </p>
              </div>
            </div>

            <!-- Image -->
            <div class="rounded-xl overflow-hidden border border-gray-100 bg-gray-50">
              <img v-if="detailImageSrc && !detailImgFailed"
                :key="detailImageSrc"
                :src="detailImageSrc"
                :alt="viewArticle?.title || 'Article'"
                class="w-full max-h-80 object-contain object-center bg-white"
                loading="lazy"
                decoding="async"
                @error="detailImgFailed = true">
              <div v-else class="flex flex-col items-center justify-center py-10 text-gray-300">
                <i class="ri-image-line text-4xl mb-2"></i>
                <span class="text-xs text-gray-400">Aucune image disponible</span>
              </div>
            </div>

            <!-- Posologie -->
            <div v-if="viewArticle?.field_posologie" class="bg-amber-50 border border-amber-100 rounded-xl p-4">
              <p class="text-xs font-semibold text-amber-700 mb-1 uppercase tracking-wide">Posologie de référence</p>
              <p class="text-sm text-gray-700 leading-relaxed whitespace-pre-line">{{ viewArticle.field_posologie }}</p>
            </div>

          </div>

          <!-- Drawer footer -->
          <div class="px-5 py-4 border-t border-gray-100 flex gap-2">
            <button @click="showDrawer = false; openEdit(viewArticle)"
              class="flex-1 inline-flex items-center justify-center gap-2 py-2.5 bg-blue-600 text-white rounded-lg text-sm font-medium hover:bg-blue-700 transition-colors">
              <i class="ri-edit-line"></i>
              Modifier
            </button>
            <button @click="showDrawer = false"
              class="px-4 py-2.5 border border-gray-200 rounded-lg text-sm text-gray-600 hover:bg-gray-50 transition-colors">
              Fermer
            </button>
          </div>

        </div>
      </transition>
    </Teleport>

  </main>
</template>

<script>
import { computed, onMounted, ref } from 'vue';
import { useArticleStore } from '../stores/index.js';
import SaveArticle from '../components/stocks/SaveArticle.vue';
import { debounce } from 'lodash';

const PAGE_SIZE = 10;

export default {
  name: 'ArticleList',
  components: { SaveArticle },
  setup() {
    const articleStore = useArticleStore();

    const loading        = ref(false);
    const showModal      = ref(false);
    const articleToEdit  = ref(null);
    const showDrawer     = ref(false);
    const viewArticle    = ref(null);
    const detailImgFailed = ref(false);
    const currentPage    = ref(0);
    const searchKeyword  = ref('');
    const selectedCategory = ref('');
    const selectedPack   = ref('');
    const categories     = ref([]);
    const packs          = ref([]);

    // ── Query ────────────────────────────────────────────────────────────────
    const queryOptions = ref({
      fields: [
        'nid', 'title',
        'field_type_pack', 'field_categorie',
        'field_nombre_par_unite', 'field_prix_unitaire',
        'field_quantite_stock', 'field_posologie',
        'field_image',
        'created',
      ],
      sort:    { val: 'created', op: 'desc' },
      filters: { status: { val: 1, op: '=' } },
      pager:   0,
      offset:  PAGE_SIZE,
    });

    // ── Pagination ────────────────────────────────────────────────────────────
    const total      = computed(() => articleStore.articles.total || 0);
    const totalPages = computed(() => Math.ceil(total.value / PAGE_SIZE));

    const paginationLabel = computed(() => {
      if (!total.value) return 'Aucun résultat';
      const from = currentPage.value * PAGE_SIZE + 1;
      const to   = Math.min((currentPage.value + 1) * PAGE_SIZE, total.value);
      return `${from}–${to} sur ${total.value} articles`;
    });

    const visiblePages = computed(() => {
      const pages = [];
      const start = Math.max(0, currentPage.value - 2);
      const end   = Math.min(totalPages.value - 1, currentPage.value + 2);
      for (let i = start; i <= end; i++) pages.push(i + 1);
      return pages;
    });

    // ── Filters state ─────────────────────────────────────────────────────────
    const hasFilter = computed(() =>
      searchKeyword.value !== '' || selectedCategory.value !== '' || selectedPack.value !== ''
    );

    // ── Fetch ─────────────────────────────────────────────────────────────────
    const fetchArticles = async () => {
      loading.value = true;
      try {
        queryOptions.value.pager = currentPage.value;
        await articleStore.fetchArticles(queryOptions.value, false);
      } finally {
        loading.value = false;
      }
    };

    const updateFilter = (key, value, op = '=') => {
      if (value === '' || value === null || value === undefined) {
        delete queryOptions.value.filters[key];
      } else {
        queryOptions.value.filters[key] = { val: value, op };
      }
    };

    // ── Search (debounced) ────────────────────────────────────────────────────
    const debouncedSearch = debounce(async () => {
      currentPage.value = 0;
      updateFilter('title', searchKeyword.value || null, 'CONTAINS');
      await fetchArticles();
    }, 400);

    const handleSearch = () => debouncedSearch();

    // ── Category / Pack filters ───────────────────────────────────────────────
    const handleCategoryFilter = async () => {
      currentPage.value = 0;
      updateFilter('field_categorie', selectedCategory.value || null);
      await fetchArticles();
    };

    const handlePackFilter = async () => {
      currentPage.value = 0;
      updateFilter('field_type_pack', selectedPack.value || null);
      await fetchArticles();
    };

    const resetFilters = async () => {
      searchKeyword.value  = '';
      selectedCategory.value = '';
      selectedPack.value   = '';
      currentPage.value    = 0;
      delete queryOptions.value.filters.title;
      delete queryOptions.value.filters.field_categorie;
      delete queryOptions.value.filters.field_type_pack;
      await fetchArticles();
    };

    // ── Pagination navigation ─────────────────────────────────────────────────
    const prevPage = async () => {
      if (currentPage.value > 0) { currentPage.value--; await fetchArticles(); }
    };
    const nextPage = async () => {
      if (currentPage.value < totalPages.value - 1) { currentPage.value++; await fetchArticles(); }
    };
    const goToPage = async (page) => {
      currentPage.value = page; await fetchArticles();
    };

    // ── Modal ─────────────────────────────────────────────────────────────────
    const openAdd = () => {
      articleToEdit.value = null;
      showModal.value     = true;
    };
    const openEdit = (article) => {
      articleToEdit.value = article;
      showModal.value     = true;
    };
    const onSaved = async () => {
      showModal.value = false;
      await fetchArticles();
    };

    // ── Drawer (view) ─────────────────────────────────────────────────────────
    const openView = (article) => {
      detailImgFailed.value = false;
      viewArticle.value = article;
      showDrawer.value = true;
    };

    // ── Helpers ───────────────────────────────────────────────────────────────
    const formatNumber = (n) =>
      n != null ? Number(n).toLocaleString('fr-MG') : '—';

    const stockBadgeClass = (qty) => {
      const n = Number(qty ?? 0);
      if (n <= 0)  return 'bg-red-100 text-red-700';
      if (n <= 10) return 'bg-orange-100 text-orange-700';
      return 'bg-green-100 text-green-700';
    };

    const formatDate = (ts) => {
      if (!ts) return '—';
      return new Date(Number(ts) * 1000).toLocaleDateString('fr-FR', {
        day: '2-digit', month: 'short', year: 'numeric',
      });
    };

    /**
     * Build a browser URL for a Drupal public stream URI (matches FileUrlGenerator paths).
     */
    const hrefFromPublicUri = (uri) => {
      if (!uri || typeof uri !== 'string' || !uri.startsWith('public://')) {
        return null;
      }
      const sub = uri.replace(/^public:\/\//, '').replace(/^\/+/, '');
      const base = (typeof window !== 'undefined' && window.APP_DATA?.publicFilesBasePath)
        ? String(window.APP_DATA.publicFilesBasePath).replace(/\/$/, '')
        : '/sites/default/files';
      try {
        return new URL(`${base}/${sub}`, window.location.origin).href;
      } catch {
        return null;
      }
    };

    /**
     * Normalise field_image from simple_json_api / entity_parser (object, array, nested image).
     */
    const articleImageUrl = (article) => {
      const img = article?.field_image;
      if (img == null || img === '') return null;
      if (typeof img === 'string') {
        if (img.startsWith('public://')) return hrefFromPublicUri(img);
        if (img.startsWith('http://') || img.startsWith('https://') || img.startsWith('/')) return img;
        return null;
      }
      if (Array.isArray(img)) {
        if (!img.length) return null;
        return articleImageUrl({ field_image: img[0] });
      }
      // Same shape as ProductCard (image style / nested).
      const nested = img.image && (typeof img.image === 'object' ? (img.image.url || img.image.uri) : img.image);
      const direct = img.url || img.file_url || nested;
      if (direct && typeof direct === 'string') {
        if (direct.startsWith('public://')) return hrefFromPublicUri(direct);
        return direct;
      }
      if (img.uri && typeof img.uri === 'string') {
        return hrefFromPublicUri(img.uri);
      }
      return null;
    };

    const detailImageSrc = computed(() => articleImageUrl(viewArticle.value));

    const stockBannerClass = (qty) => {
      const n = Number(qty ?? 0);
      if (n <= 0)  return 'bg-red-50 text-red-700 border border-red-100';
      if (n <= 10) return 'bg-orange-50 text-orange-700 border border-orange-100';
      return 'bg-green-50 text-green-700 border border-green-100';
    };

    // ── Lifecycle ─────────────────────────────────────────────────────────────
    onMounted(async () => {
      // Load articles
      await fetchArticles();

      // Load categories for filter dropdown
      try {
        await articleStore.fetchCategories({
          fields: ['tid', 'name'],
          sort:   { val: 'name', op: 'asc' },
          pager:  0,
          offset: 1000,
        });
        categories.value = articleStore.categories.rows;
      } catch (e) { /* silent */ }

      // Load packs for filter dropdown
      try {
        await articleStore.fetchTypePack({
          fields: ['tid', 'name'],
          sort:   { val: 'name', op: 'asc' },
          pager:  0,
          offset: 1000,
        });
        packs.value = articleStore.packs.rows;
      } catch (e) { /* silent */ }
    });

    return {
      articleStore, loading,
      showModal, articleToEdit,
      showDrawer, viewArticle,
      currentPage, totalPages, visiblePages, paginationLabel,
      searchKeyword, selectedCategory, selectedPack,
      categories, packs, hasFilter,
      handleSearch, handleCategoryFilter, handlePackFilter, resetFilters,
      prevPage, nextPage, goToPage,
      openAdd, openEdit, onSaved, openView,
      formatNumber, formatDate, stockBadgeClass, stockBannerClass, articleImageUrl,
      detailImageSrc, detailImgFailed,
    };
  },
};
</script>

<style scoped>
/* Backdrop fade */
.fade-enter-active, .fade-leave-active { transition: opacity 0.25s ease; }
.fade-enter-from, .fade-leave-to       { opacity: 0; }

/* Drawer slide from right */
.slide-enter-active, .slide-leave-active { transition: transform 0.28s cubic-bezier(0.4, 0, 0.2, 1); }
.slide-enter-from, .slide-leave-to       { transform: translateX(100%); }
</style>
