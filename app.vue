<template>
  <div class="min-h-screen bg-slate-50 p-4 md:p-10 font-sans text-slate-900">
    <div class="max-w-7xl mx-auto">
      <header class="flex flex-col md:flex-row justify-between items-center mb-12 gap-4">
        <div class="flex items-center gap-3">
          <div class="bg-blue-600 p-2 rounded-xl rotate-3 shadow-lg text-white">
            <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24"><path fill="currentColor" d="M12 18H6v-2h6v2M18 14H6v-2h12v2m0-4H6V8h12v2m2-6v16c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h14c1.1 0 2 .9 2 2Z"/></svg>
          </div>
          <h1 class="text-3xl font-black tracking-tighter">NEWS<span class="text-blue-600">WAVE</span></h1>
        </div>
        <div class="text-sm font-bold text-slate-400 uppercase tracking-widest bg-white px-5 py-2 rounded-full shadow-sm border border-slate-100">
          {{ currentDate }}
        </div>
      </header>

      <section class="grid grid-cols-1 md:grid-cols-4 gap-4 mb-10 bg-white p-6 rounded-3xl shadow-sm border border-slate-100">
        <div class="md:col-span-2 relative">
          <input v-model="searchQuery" type="text" placeholder="Cari judul berita..." class="w-full pl-12 pr-4 py-3 rounded-2xl bg-slate-50 border-none focus:ring-2 focus:ring-blue-500 outline-none transition-all" />
          <span class="absolute left-4 top-3.5 opacity-30">🔍</span>
        </div>
        <select v-model="selectedAuthor" class="bg-slate-50 border-none rounded-2xl py-3 px-4 outline-none focus:ring-2 focus:ring-blue-500 cursor-pointer">
          <option value="">Semua Penulis</option>
          <option v-for="author in authors" :key="author" :value="author">{{ author }}</option>
        </select>
        <select v-model="sortBy" class="bg-slate-50 border-none rounded-2xl py-3 px-4 outline-none focus:ring-2 focus:ring-blue-500 cursor-pointer">
          <option value="newest">Terbaru</option>
          <option value="oldest">Terlama</option>
        </select>
      </section>

      <div v-if="pending" class="flex justify-center py-20">
        <span class="loading loading-spinner loading-lg text-blue-600"></span>
      </div>

      <div v-else-if="filteredArticles.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <article v-for="article in filteredArticles" :key="article.url" class="group bg-white rounded-3xl shadow-sm hover:shadow-2xl hover:-translate-y-2 transition-all duration-500 border border-slate-100 flex flex-col overflow-hidden">
          
          <div class="h-48 overflow-hidden bg-slate-200">
            <img 
              v-if="article.urlToImage" 
              :src="article.urlToImage" 
              :alt="article.title"
              class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
            />
            <div v-else class="w-full h-full flex items-center justify-center text-slate-400 font-bold italic">
              NewsWave Image
            </div>
          </div>

          <div class="p-7 flex flex-col flex-1">
            <div class="flex items-center justify-between mb-5">
              <span class="px-3 py-1 rounded-lg bg-blue-50 text-blue-600 text-[10px] font-bold uppercase tracking-wider">
                {{ article.author || 'Anonim' }}
              </span>
              <span class="text-[10px] text-slate-400 font-bold uppercase">
                {{ formatDate(article.publishedAt) }}
              </span>
            </div>

            <h2 class="text-xl font-extrabold mb-4 group-hover:text-blue-600 transition-colors leading-tight line-clamp-2">
              {{ article.title }}
            </h2>
            
            <p class="text-slate-500 text-sm leading-relaxed mb-8 line-clamp-3">
              {{ article.description || article.content }}
            </p>

            <div class="mt-auto pt-6 border-t border-slate-50 flex justify-end">
              <a :href="article.url" target="_blank" class="text-sm font-bold text-blue-600 flex items-center gap-2 group/btn">
                Baca Selengkapnya <span class="group-hover/btn:translate-x-1 transition-transform">→</span>
              </a>
            </div>
          </div>
        </article>
      </div>

      <div v-else class="text-center py-20 bg-white rounded-3xl border-2 border-dashed border-slate-200">
        <p class="text-slate-400 font-bold text-lg">Maaf, berita tidak ditemukan. 🏝️</p>
      </div>
    </div>
  </div>
</template>

<script setup>
const API_URL = 'https://api.npoint.io/749e4cc46af7d03db38a';

const searchQuery = ref('');
const selectedAuthor = ref('');
const sortBy = ref('newest');
const currentDate = new Intl.DateTimeFormat('id-ID', { dateStyle: 'full' }).format(new Date());

const { data: response, pending } = await useFetch(API_URL);

// Mengambil array articles dari dalam objek response
const articles = computed(() => response.value?.articles || []);

// Mengambil list penulis unik
const authors = computed(() => {
  const list = articles.value.map(a => a.author).filter(Boolean);
  return [...new Set(list)];
});

const filteredArticles = computed(() => {
  let result = [...articles.value];
  
  if (searchQuery.value) {
    result = result.filter(a => a.title.toLowerCase().includes(searchQuery.value.toLowerCase()));
  }
  
  if (selectedAuthor.value) {
    result = result.filter(a => a.author === selectedAuthor.value);
  }

  // Sort menggunakan publishedAt
  result.sort((a, b) => {
    const dA = new Date(a.publishedAt || 0);
    const dB = new Date(b.publishedAt || 0);
    return sortBy.value === 'newest' ? dB - dA : dA - dB;
  });
  
  return result;
});

const formatDate = (dateString) => {
  if (!dateString) return "Baru Saja";
  const d = new Date(dateString);
  if (isNaN(d.getTime())) return "Format Salah";

  return d.toLocaleDateString('id-ID', { 
    day: 'numeric', 
    month: 'short', 
    year: 'numeric' 
  });
};
</script>