<template>
    <!-- Modal Ajout/Modification Produit -->
    <div>
        <PageLoader v-if="loader" />
        <div class="bg-white rounded-xl shadow-xl max-w-2xl w-full mx-4 max-h-[90vh] overflow-y-auto">
            <div class="px-6 py-2 border-b border-gray-200 flex items-center justify-between">
                <h3 class="text-lg font-bold text-gray-900">Ajouter un Stock</h3>
                <button class="p-2 text-gray-400 hover:text-gray-600 transition-colors" @click="$emit('close')">
                    <div class="w-6 h-6 flex items-center justify-center">
                        <i class="ri-close-line"></i>
                    </div>
                </button>
            </div>
            <form class="p-6 space-y-3">
                <div>
                    <div class="relative">
                        <label class="block text-sm font-medium text-gray-700 mb-2">Nom du produit<span
                                class="text-red-500"> *</span></label>

                        <!-- Read-only in edit mode -->
                        <input type="text" v-model="searchKeyWord" v-if="isEdit"
                            class="w-full bg-gray-200 px-3 py-2 border border-gray-300 !rounded-button focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent text-sm"
                            readonly>

                        <!-- Clickable trigger in add mode -->
                        <div v-else class="relative">
                            <div @click="openArticlePicker"
                                class="w-full px-3 py-2 border border-gray-300 !rounded-button cursor-pointer flex items-center justify-between text-sm"
                                :class="form.field_article ? 'bg-white text-gray-900' : 'bg-white text-gray-400'">
                                <span>{{ searchKeyWord || 'Sélectionner un article...' }}</span>
                                <i class="ri-search-line text-gray-400"></i>
                            </div>
                        </div>

                        <input type="text" v-model="form.field_article" hidden>
                        <p v-if="errors.field_article" class="text-red-500 text-xs mt-1">Le nom du produit est requis</p>
                    </div>
                </div>

                <!-- Article picker panel -->
                <div v-if="showList && !isEdit" @mousedown.prevent
                    class="border border-gray-300 rounded-lg bg-white shadow-lg z-50">

                    <!-- Search bar inside panel -->
                    <div class="p-2 border-b border-gray-100 flex items-center gap-2">
                        <div class="relative flex-1">
                            <i class="ri-search-line absolute left-2 top-1/2 -translate-y-1/2 text-gray-400 text-sm"></i>
                            <input
                                ref="filterInput"
                                type="text"
                                v-model="filterKeyword"
                                @input="handleFilter"
                                class="w-full pl-7 pr-3 py-1.5 border border-gray-200 rounded-md text-sm focus:outline-none focus:ring-2 focus:ring-primary"
                                placeholder="Filtrer les articles...">
                        </div>
                        <button @click="showList = false" class="text-gray-400 hover:text-gray-600 p-1">
                            <i class="ri-close-line text-base"></i>
                        </button>
                    </div>

                    <!-- List -->
                    <div class="max-h-52 overflow-y-auto">
                        <div v-if="loading" class="flex flex-col items-center justify-center py-6">
                            <div class="w-7 h-7 border-4 border-gray-200 border-t-blue-600 rounded-full animate-spin"></div>
                            <p class="text-center text-xs text-gray-500 mt-2">Chargement...</p>
                        </div>
                        <div v-else-if="articleStore.articles.rows.length" class="divide-y divide-gray-100">
                            <div v-for="article in articleStore.articles.rows" :key="article.nid"
                                class="flex items-center px-3 py-2 hover:bg-blue-50 cursor-pointer transition-colors"
                                @click="selectArticle(article)">
                                <div class="flex-1 min-w-0">
                                    <p class="text-sm font-medium text-gray-900 truncate">{{ article.title }}</p>
                                </div>
                                <i class="ri-arrow-right-s-line text-gray-400 flex-shrink-0"></i>
                            </div>
                        </div>
                        <div v-else class="py-6 text-center">
                            <i class="ri-file-search-line text-2xl text-gray-300"></i>
                            <p class="text-sm text-gray-400 mt-1">Aucun article trouvé</p>
                        </div>
                    </div>

                    <!-- Pagination footer -->
                    <div class="flex items-center justify-between px-3 py-2 border-t border-gray-100 bg-gray-50 rounded-b-lg">
                        <span class="text-xs text-gray-500">
                            {{ paginationLabel }}
                        </span>
                        <div class="flex gap-1">
                            <button @click="prevPage"
                                :disabled="currentPage === 0"
                                class="px-2 py-1 text-xs rounded border border-gray-200 disabled:opacity-40 disabled:cursor-not-allowed hover:bg-gray-100 transition-colors">
                                <i class="ri-arrow-left-s-line"></i>
                            </button>
                            <button @click="nextPage"
                                :disabled="!hasNextPage"
                                class="px-2 py-1 text-xs rounded border border-gray-200 disabled:opacity-40 disabled:cursor-not-allowed hover:bg-gray-100 transition-colors">
                                <i class="ri-arrow-right-s-line"></i>
                            </button>
                        </div>
                    </div>
                </div>
                <div v-if="selectedArticle">
                    <div
                        class="grid grid-cols-1 md:grid-cols-2 gap-6 p-3 bg-blue-50 rounded-lg border border-blue-200 mb-2">
                        <div>
                            <p class="text-xs font-medium text-blue-900">Type pack: <span
                                    class="text-xs text-blue-600">{{ selectedArticle.field_type_pack?.title || "Non renseigné" }}</span>
                            </p>
                        </div>
                        <div class="flex items-center justify-between">
                            <p class="text-xs font-medium text-blue-900">Quantité par pack: <span
                                    class="text-xs text-blue-600">{{ selectedArticle.field_nombre_par_unite }}</span>
                            </p>
                            <button type="button" @click="openEditArticle"
                                class="inline-flex items-center gap-1 text-xs px-2 py-1 bg-blue-600 text-white rounded hover:bg-blue-700 transition-colors whitespace-nowrap">
                                <i class="ri-edit-line"></i>
                                Modifier article
                            </button>
                        </div>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-2">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Combien de pack?<span
                                    class="text-red-500">
                                    *</span></label>
                            <input type="number" min="1" v-model="form.field_quantite"
                                class="w-full px-3 py-2 border border-gray-300 !rounded-button focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent text-sm">
                            <p v-if="errors.field_quantite" class="text-red-500 text-xs">Veuillez ajouter une valeur
                                supérieure à 0</p>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Quantité unitaire<span
                                    class="text-red-500">
                                    *</span></label>
                            <input type="number" min="1" v-model="form.field_quantite_unitaire" readonly
                                class="w-full px-3 py-2 border bg-gray-100 border-gray-300 !rounded-button focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent text-sm">
                            <p v-if="errors.field_quantite_unitaire" class="text-red-500 text-xs">Veuillez ajouter une
                                valeur supérieure à 0</p>
                        </div>
                    </div>
                    <div
                        class="grid grid-cols-1 md:grid-cols-2 gap-6 p-3 bg-green-50 rounded-lg border border-green-200 mb-2">
                        <div>
                            <p class="text-xs font-medium text-green-900">Quantité en stock actuelle: <span
                                    class="text-xs text-green-600">{{ selectedArticle.field_quantite_stock }}</span>
                            </p>
                        </div>
                    </div>
                    <div class="mb-2">
                        <label class="block text-sm font-medium text-gray-700 mb-2">Fournisseurs</label>
                        <div class="relative">
                            <select v-model="form.field_fournisseur"
                                class="w-full px-3 py-2 bg-white border border-gray-300 !rounded-button focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent text-sm">
                                <option value="">Sélectionner le fournisseur</option>
                                <option v-for="supp in suppliers" :key="supp.nid" :value="supp.nid">
                                    {{ supp.title }}
                                </option>
                            </select>
                        </div>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-2">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Prix unitaire (Ar)<span
                                    class="text-red-500"> *</span></label>
                            <input type="number" v-model="form.field_prix_d_achat" min="1"
                                class="w-full px-3 py-2 border border-gray-300 !rounded-button focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent text-sm"
                                placeholder="0">
                            <p v-if="errors.field_prix_d_achat" class="text-red-500 text-xs">Veuillez ajouter un prix
                                valide
                            </p>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Prix de vente (Ar)<span
                                    class="text-red-500"> *</span></label>
                            <input type="number" v-model="form.field_prix_unitaire" min="1"
                                class="w-full px-3 py-2 border border-gray-300 !rounded-button focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent text-sm"
                                placeholder="0">
                            <p v-if="errors.field_prix_unitaire" class="text-red-500 text-xs">Veuillez ajouter un prix
                                valide</p>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-2">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Date d'achat</label>
                            <input type="date" v-model="form.field_date"
                                class="w-full px-3 py-2 border border-gray-300 !rounded-button focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent text-sm"
                                placeholder="Date d'achat">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Date de péremption</label>
                            <input type="date" v-model="form.field_peremption"
                                class="w-full px-3 py-2 border border-gray-300 !rounded-button focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent text-sm"
                                placeholder="Date de péremption">
                        </div>
                    </div>
                </div>

                <div class="flex items-center justify-end space-x-4 pt-4">
                    <button type="button"
                        class="flex-1 px-4 py-2 text-gray-700 bg-gray-100 hover:bg-gray-200 !rounded-button whitespace-nowrap"
                        @click.prevent="cancelAdd">
                        Annuler
                    </button>
                    <button @click.prevent="handleSaveArticle"
                        class="flex-1 px-4 py-2 bg-secondary text-white hover:bg-green-600 !rounded-button whitespace-nowrap">
                        Enregistrer
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Edit Article overlay -->
    <Teleport to="body">
        <div v-if="showEditArticle"
            class="fixed inset-0 bg-black/60 flex items-center justify-center z-[9999] px-4"
            @click.self="showEditArticle = false">
            <SaveArticle
                :article="selectedArticle"
                :categories="[]"
                @closeArticleModal="showEditArticle = false"
                @articleSaved="onArticleSaved" />
        </div>
    </Teleport>
</template>

<script>
import { computed, nextTick, reactive, ref, watch } from 'vue';
import { useArticleStore, useStockStore } from '../../stores/index.js';
import PageLoader from '../PageLoader.vue';
import SaveArticle from './SaveArticle.vue';
import { toast } from 'vue-sonner';
import { debounce } from 'lodash';

const PAGE_SIZE = 10;

export default {
    name: "SaveStock",
    components: { PageLoader, SaveArticle },
    props: {
        suppliers: { type: Array, required: true },
        stock:     { type: Object, required: false },
    },
    emits: ['addStocks', 'close', 'updateStock'],
    setup(props, { emit }) {
        const stockStore   = useStockStore();
        const articleStore = useArticleStore();
        const loader       = ref(false);
        const loading      = ref(false);
        const showList     = ref(false);
        const selectedArticle = ref(null);
        const searchKeyWord   = ref('');
        const filterKeyword   = ref('');
        const filterInput     = ref(null);
        const currentPage     = ref(0);
        const showEditArticle = ref(false);

        const form = reactive({
            entity_type:           'node',
            bundle:                'stock',
            title:                 'stock-' + Date.now(),
            field_article:         '',
            field_fournisseur:     '',
            field_peremption:      1,
            status:                1,
            field_prix_d_achat:    '',
            field_prix_unitaire:   '',
            field_quantite:        0,
            field_quantite_unitaire: 0,
            field_date:            '',
        });

        const isEdit = computed(() => props.stock && props.stock.nid);

        const errors = reactive({
            field_prix_unitaire:     false,
            field_peremption:        false,
            field_prix_d_achat:      false,
            field_quantite:          false,
            field_article:           false,
            field_quantite_unitaire: false,
        });

        // ── Pagination helpers ────────────────────────────────────────────────
        const total      = computed(() => articleStore.articles.total || 0);
        const hasNextPage = computed(() => (currentPage.value + 1) * PAGE_SIZE < total.value);

        const paginationLabel = computed(() => {
            if (!total.value) return 'Aucun résultat';
            const from = currentPage.value * PAGE_SIZE + 1;
            const to   = Math.min((currentPage.value + 1) * PAGE_SIZE, total.value);
            return `${from}–${to} sur ${total.value}`;
        });

        // ── Query options ─────────────────────────────────────────────────────
        const queryOptionsArticle = ref({
            fields: ['nid', 'title', 'field_type_pack', 'field_nombre_par_unite', 'field_quantite_stock'],
            sort:   { val: 'title', op: 'asc' },
            filters: { status: { val: 1, op: '=' } },
            pager:  0,
            offset: PAGE_SIZE,
        });

        const fetchArticles = async () => {
            loading.value = true;
            try {
                queryOptionsArticle.value.pager = currentPage.value;
                await articleStore.fetchArticles(queryOptionsArticle.value, false);
            } catch (e) {
                console.error('Erreur chargement articles', e);
            } finally {
                loading.value = false;
            }
        };

        // ── Article picker open ───────────────────────────────────────────────
        const openArticlePicker = async () => {
            currentPage.value  = 0;
            filterKeyword.value = '';
            delete queryOptionsArticle.value.filters.title;
            showList.value = true;
            await fetchArticles();
            await nextTick();
            filterInput.value?.focus();
        };

        // ── Filter (debounced) ────────────────────────────────────────────────
        const debouncedFilter = debounce(async () => {
            currentPage.value = 0;
            if (filterKeyword.value) {
                queryOptionsArticle.value.filters.title = { val: filterKeyword.value, op: 'CONTAINS' };
            } else {
                delete queryOptionsArticle.value.filters.title;
            }
            await fetchArticles();
        }, 400);

        const handleFilter = () => debouncedFilter();

        // ── Pagination ────────────────────────────────────────────────────────
        const prevPage = async () => {
            if (currentPage.value > 0) {
                currentPage.value--;
                await fetchArticles();
            }
        };

        const nextPage = async () => {
            if (hasNextPage.value) {
                currentPage.value++;
                await fetchArticles();
            }
        };

        // ── Selection ─────────────────────────────────────────────────────────
        const selectArticle = (article) => {
            if (article) {
                form.field_article    = article.nid;
                selectedArticle.value = article;
                searchKeyWord.value   = article.title;
            } else {
                form.field_article    = '';
                selectedArticle.value = null;
                searchKeyWord.value   = '';
            }
            showList.value = false;
        };

        // ── Validation ────────────────────────────────────────────────────────
        const validateForm = () => {
            let isValid = true;
            errors.field_prix_unitaire     = false;
            errors.field_peremption        = false;
            errors.field_prix_d_achat      = false;
            errors.field_quantite          = false;
            errors.field_quantite_unitaire = false;
            errors.field_article           = false;

            if (!form.field_article || Number(form.field_article) <= 0) {
                errors.field_article = true; isValid = false;
            }
            if (!form.field_prix_unitaire || Number(form.field_prix_unitaire) <= 0) {
                errors.field_prix_unitaire = true; isValid = false;
            }
            if (!form.field_prix_d_achat || Number(form.field_prix_d_achat) <= 0) {
                errors.field_prix_d_achat = true; isValid = false;
            }
            if (!form.field_quantite || Number(form.field_quantite) <= 0) {
                errors.field_quantite = true; isValid = false;
            }
            return isValid;
        };

        // ── Save ──────────────────────────────────────────────────────────────
        const handleSaveArticle = async () => {
            if (!validateForm()) return;
            try {
                const payload = { ...form };
                if (!form.field_fournisseur) delete payload.field_fournisseur;
                if (isEdit.value) {
                    payload.nid   = props.stock.nid;
                    payload.title = props.stock.title;
                } else {
                    delete payload.nid;
                }
                loader.value = true;
                await stockStore.createStock(payload);
                if (stockStore.error) { toast.error("Erreur lors de l'enregistrement."); return; }
                toast.success(isEdit.value ? 'Modification réussie' : 'Stock enregistré avec succès');
                emit(isEdit.value ? 'updateStock' : 'addStocks');
                emit('close');
                resetForm();
            } catch (e) {
                console.error(e);
            } finally {
                loader.value = false;
            }
        };

        const resetForm = () => {
            form.field_article       = '';
            form.field_quantite      = 1;
            form.field_fournisseur   = '';
            form.field_prix_d_achat  = '';
            form.field_prix_unitaire = '';
            form.field_date          = '';
            form.field_peremption    = '';
            searchKeyWord.value      = '';
            selectedArticle.value    = null;
        };

        const cancelAdd = () => { emit('close'); resetForm(); };

        // ── Edit article overlay ───────────────────────────────────────────────
        const openEditArticle = () => {
            showEditArticle.value = true;
        };

        const onArticleSaved = async (savedData) => {
            // Refresh article data shown in the info box after edit
            showEditArticle.value = false;
            if (selectedArticle.value) {
                // Optimistically update local display values
                selectedArticle.value = {
                    ...selectedArticle.value,
                    title:                savedData.title ?? selectedArticle.value.title,
                    field_nombre_par_unite: savedData.field_nombre_par_unite ?? selectedArticle.value.field_nombre_par_unite,
                    field_prix_unitaire:   savedData.field_prix_unitaire ?? selectedArticle.value.field_prix_unitaire,
                };
                searchKeyWord.value = selectedArticle.value.title;
            }
        };

        // ── Watchers ──────────────────────────────────────────────────────────
        watch(() => props.stock, (stock) => {
            if (!stock) return;
            form.title                = stock.title;
            searchKeyWord.value       = stock.field_article?.title || '';
            form.field_article        = stock.field_article?.nid;
            form.field_quantite       = stock.field_quantite;
            form.field_fournisseur    = stock.field_fournisseur?.nid || '';
            form.field_prix_d_achat   = stock.field_prix_d_achat;
            form.field_prix_unitaire  = stock.field_prix_unitaire;
            form.field_date           = stock.field_date;
            form.field_peremption     = stock.field_peremption;
        }, { immediate: true });

        watch([() => form.field_quantite, () => selectedArticle.value?.field_nombre_par_unite],
            ([q, n]) => { form.field_quantite_unitaire = (q > 0 && n > 0) ? q * n : 0; },
            { immediate: true }
        );

        return {
            form, errors, loader, loading,
            showList, searchKeyWord, filterKeyword, filterInput,
            articleStore, selectedArticle, isEdit,
            currentPage, hasNextPage, paginationLabel,
            openArticlePicker, handleFilter, selectArticle,
            prevPage, nextPage,
            handleSaveArticle, cancelAdd,
            showEditArticle, openEditArticle, onArticleSaved,
        };
    }
}
</script>

<style></style>loading