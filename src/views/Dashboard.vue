<template>
  <div class="min-h-screen bg-gray-100 py-10 px-4">
    <h1 class="text-3xl font-extrabold text-gray-800 mb-2">📊 Dashboard</h1>
    <p class="mb-8 text-gray-600">Welcome to the admin dashboard. Here’s a quick overview of your platform.</p>

    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-2 gap-6">
      <!-- Users Card -->
      <div
        class="bg-white rounded-xl shadow-lg p-6 flex items-center space-x-4 hover:shadow-2xl transition"
      >
        <div class="bg-blue-100 text-blue-600 rounded-full p-4">
          <svg
            class="w-8 h-8"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M17 20h5v-2a4 4 0 00-3-3.87M9 20H4v-2a4 4 0 013-3.87m6-2a4 4 0 10-8 0 4 4 0 008 0zm6-2a4 4 0 10-8 0 4 4 0 008 0z"
            />
          </svg>
        </div>
        <div>
          <div class="text-2xl font-bold">{{ usersTotal }}</div>
          <div class="text-gray-500">Users</div>
        </div>
      </div>

      <!-- Teachers Card -->
      <div
        class="bg-white rounded-xl shadow-lg p-6 flex items-center space-x-4 hover:shadow-2xl transition"
      >
        <div class="bg-green-100 text-green-600 rounded-full p-4">
          <svg
            class="w-8 h-8"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M12 14l9-5-9-5-9 5 9 5zm0 7v-7m0 0l-9-5m9 5l9-5"
            />
          </svg>
        </div>
        <div>
          <div class="text-2xl font-bold">{{ teachersTotal }}</div>
          <div class="text-gray-500">Teachers</div>
        </div>
      </div>

      <!-- Courses Card -->
      <div
        class="bg-white rounded-xl shadow-lg p-6 flex items-center space-x-4 hover:shadow-2xl transition"
      >
        <div class="bg-yellow-100 text-yellow-600 rounded-full p-4">
          <svg
            class="w-8 h-8"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M12 20l9-5-9-5-9 5 9 5zm0-7V4m0 9l-9-5m9 5l9-5"
            />
          </svg>
        </div>
        <div>
          <div class="text-2xl font-bold">{{ coursesTotal }}</div>
          <div class="text-gray-500">Courses</div>
        </div>
      </div>

      <!-- Stocks Card -->
      <div
        class="bg-white rounded-xl shadow-lg p-6 flex items-center space-x-4 hover:shadow-2xl transition"
      >
        <div class="bg-pink-100 text-pink-600 rounded-full p-4">
          <svg
            class="w-8 h-8"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M3 17v2a2 2 0 002 2h14a2 2 0 002-2v-2M16 11V7a4 4 0 00-8 0v4M5 17h14"
            />
          </svg>
        </div>
        <div>
          <div class="text-2xl font-bold">{{ stocksTotal }}</div>
          <div class="text-gray-500">Stocks</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: "Dashboard",
  data() {
    return {
      users: [],
      usersTotal: 0,
      teachers: [],
      teachersTotal: 0,
      courses: [],
      coursesTotal: 0,
      stocks: [],
      stocksTotal: 0,
    };
  },
  async created() {
    const [usersRes, teachersRes, coursesRes, stocksRes] = await Promise.all([
      this.fetchDataWithTotal("/api/users"),
      this.fetchDataWithTotal("/api/teachers"),
      this.fetchDataWithTotal("/api/courses"),
      this.fetchDataWithTotal("/api/stocks"),
    ]);

    this.users = usersRes.items;
    this.usersTotal = usersRes.total;

    this.teachers = teachersRes.items;
    this.teachersTotal = teachersRes.total;

    this.courses = coursesRes.items;
    this.coursesTotal = coursesRes.total;

    this.stocks = stocksRes.items;
    this.stocksTotal = stocksRes.total;
  },
  methods: {
    async fetchDataWithTotal(url) {
      try {
        const token = localStorage.getItem('token');
        const headers = {};
        if (token) {
          headers['Authorization'] = `Bearer ${token}`;
        }

        const { data } = await axios.get(`${import.meta.env.VITE_API_BASE_URL}${url}`, {
          headers
        });
        console.log(`Response from ${url}:`, data); // debug

        // Plain array response
        if (Array.isArray(data)) {
          return { items: data, total: data.length };
        }

        // Paginate-v2 style response
        if (Array.isArray(data.docs)) {
          return { items: data.docs, total: data.totalDocs };
        }

        // REST style data inside "data" key
        if (Array.isArray(data.data)) {
          return { items: data.data, total: data.total || data.data.length };
        }

        // Fallback: find array in any key, use total/count if any
        const key = Object.keys(data).find((k) => Array.isArray(data[k]));
        if (key) {
          return {
            items: data[key],
            total: data.total || data.count || data[key].length,
          };
        }

        return { items: [], total: 0 };
      } catch (error) {
        console.error(`Error fetching ${url}:`, error);
        return { items: [], total: 0 };
      }
    },
  },
};
</script>
