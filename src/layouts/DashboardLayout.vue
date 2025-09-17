<template>
  <div class="min-h-screen flex bg-gray-50">
    <!-- Sidebar -->
    <aside class="w-64 bg-white shadow-lg p-6 flex flex-col justify-between">
      <div>
        <h2 class="flex items-center justify-center text-xl font-bold text-indigo-600 mb-6">
          HRMS
        </h2>
        <hr class="my-4 border-gray-300" />
        <nav class="space-y-2">
          <RouterLink
            v-for="link in links"
            :key="link.name"
            :to="link.to"
            class="flex items-center gap-3 px-4 py-2 rounded-lg text-gray-700 hover:bg-indigo-100"
            :class="{ 'bg-indigo-100 text-indigo-700 font-semibold': isActive(link.to) }"
          >
            <component :is="link.icon" class="h-5 w-5" />
            <span>{{ link.name }}</span>
          </RouterLink>
        </nav>
      </div>

      <!-- Logout -->
      <button
        @click="handleLogout"
        class="mt-8 px-4 py-2 rounded-lg bg-red-100 text-red-700 hover:bg-red-200 transition"
      >
        Logout
      </button>
    </aside>

    <!-- Main Content -->
    <main class="flex-1 p-8">
      <router-view />
    </main>
  </div>
</template>

<script>
import {
  BookOpen,
  CandlestickChart,
  GraduationCap,
  LayoutDashboard,
  UserCircle,
  Users,
} from 'lucide-vue-next'

export default {
  name: 'DashboardLayout',
  data() {
    return {
      userRole: null,
      allLinks: [
        {
          name: 'Dashboard',
          to: '/dashboard',
          roles: ['admin', 'editor', 'member', 'user'],
          icon: LayoutDashboard,
        },
        { name: 'Users', to: '/users', roles: ['admin'], icon: Users },
        { name: 'Teachers', to: '/teachers', roles: ['admin', 'editor'], icon: GraduationCap },
        { name: 'Stocks', to: '/stocks', roles: ['admin', 'editor'], icon: CandlestickChart },
        {
          name: 'Courses',
          to: '/courses',
          roles: ['admin', 'editor', 'member', 'user'],
          icon: BookOpen,
        },
        {
          name: 'Profile',
          to: '/profile',
          roles: ['admin', 'editor', 'member', 'user'],
          icon: UserCircle,
        },
      ],
    }
  },
  computed: {
    links() {
      if (!this.userRole) return []
      return this.allLinks.filter((link) => link.roles.includes(this.userRole))
    },
  },
  created() {
    this.userRole = this.getUserRole()
  },
  methods: {
    getUserRole() {
      const token = localStorage.getItem('token')
      if (token) {
        try {
          const payload = JSON.parse(atob(token.split('.')[1]))
          return payload.role
        } catch (e) {
          console.error('Invalid token:', e)
          this.handleLogout()
          return null
        }
      }
      return null
    },
    isActive(route) {
      return this.$route.path === route
    },
    handleLogout() {
      localStorage.removeItem('token')
      this.$router.push('/')
    },
  },
}
</script>
