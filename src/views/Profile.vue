<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100">
    <!-- Loading State -->
    <div v-if="loading" class="flex items-center justify-center min-h-screen">
      <div class="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
    </div>

    <!-- Error State -->
    <div v-else-if="error" class="flex items-center justify-center min-h-screen">
      <div class="text-center bg-white p-8 rounded-xl shadow-lg max-w-md mx-auto">
        <div v-if="isAuthError" class="mb-6">
          <div class="w-16 h-16 mx-auto mb-4 bg-blue-100 rounded-full flex items-center justify-center">
            <svg class="w-8 h-8 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path>
            </svg>
          </div>
          <h3 class="text-xl font-bold text-gray-900 mb-2">Authentication Required</h3>
          <p class="text-gray-600 mb-4">Please log in to view your profile</p>

          <div class="bg-blue-50 border border-blue-200 rounded-lg p-4 mb-4 text-left">
            <h4 class="font-semibold text-blue-900 mb-2">Demo Credentials:</h4>
            <div class="text-sm text-blue-800 space-y-1">
              <div><span class="font-medium">Username:</span> <code class="bg-blue-100 px-2 py-1 rounded">demo</code></div>
              <div><span class="font-medium">Password:</span> <code class="bg-blue-100 px-2 py-1 rounded">password123</code></div>
            </div>
          </div>

          <button
            @click="goToLogin"
            class="w-full px-6 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors font-medium mb-3"
          >
            Go to Login Page
          </button>
        </div>

        <div v-else>
          <div class="text-red-600 text-xl mb-4">{{ error }}</div>
        </div>

        <div v-if="debugInfo" class="text-sm text-gray-600 mb-4 p-3 bg-gray-50 rounded">
          <p><strong>API URL:</strong> {{ debugInfo.url }}</p>
          <p><strong>Status:</strong> {{ debugInfo.status }}</p>
          <p><strong>Token:</strong> {{ debugInfo.hasToken ? 'Present' : 'Missing' }}</p>
        </div>

        <div class="flex gap-2">
          <button
            @click="fetchProfile"
            class="flex-1 px-4 py-2 bg-gray-600 text-white rounded-lg hover:bg-gray-700 transition-colors"
          >
            Try Again
          </button>
          <button
            @click="refreshProfile"
            class="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors text-sm"
          >
            Refresh
          </button>
          <button
            @click="clearCachedData"
            class="px-4 py-2 bg-red-600 text-white rounded-lg hover:bg-red-700 transition-colors text-sm"
          >
            Clear Cache
          </button>
          <button
            @click="showApiConfig = true"
            class="flex-1 px-4 py-2 bg-gray-600 text-white rounded-lg hover:bg-gray-700 transition-colors"
          >
            API Settings
          </button>
        </div>
      </div>
    </div>

    <!-- Profile Content -->
    <div v-else class="max-w-6xl mx-auto p-4 space-y-6">
      <!-- Profile Header -->
      <div class="bg-white rounded-2xl shadow-lg overflow-hidden">
        <!-- Added gradient background header -->
        <div class="bg-gradient-to-r from-blue-600 to-indigo-600 h-32"></div>
        <div class="px-6 pb-6">
          <div class="flex flex-col md:flex-row items-start md:items-end gap-6 -mt-16">
            <!-- Avatar -->
            <div class="relative">
              <img
              :src="avatarUrl"
                :alt="profile.name"
                class="w-32 h-32 rounded-full object-cover border-4 border-white shadow-xl"
              >
              <!-- Added camera icon for profile picture upload -->
              <button
                v-if="isOwnProfile"
                @click="openAvatarUpload"
                class="absolute bottom-2 right-2 bg-blue-600 text-white p-2 rounded-full hover:bg-blue-700 transition-colors shadow-lg"
              >
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"></path>
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z"></path>
                </svg>
              </button>
            </div>

            <!-- Profile Info -->
            <div class="flex-1 mt-4">
              <div v-if="!isEditing" class="space-y-3">
                <h1 class="text-3xl md:text-4xl font-bold text-gray-900">
                  {{ profile.name }}
                </h1>
                <div class="text-gray-600 flex flex-wrap items-center gap-x-4 gap-y-1">
                  <span class="flex items-center">
                    <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5.121 17.804A13.937 13.937 0 0112 16c2.5 0 4.847.655 6.879 1.804M15 10a3 3 0 11-6 0 3 3 0 016 0z" /></svg>
                    @{{ profile.username }}
                  </span>
                  <span class="flex items-center">
                    <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 12a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12"></path></svg>
                    {{ profile.email }}
                  </span>
                  <span v-if="profile.age" class="flex items-center">
                    <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" /></svg>
                    {{ profile.age }} years old
                  </span>
                </div>
                <p v-if="profile.bio" class="text-gray-700 text-lg">{{ profile.bio }}</p>
              </div>
              <form v-else @submit.prevent="updateProfile" class="space-y-4">
                <input v-model="editForm.name" type="text" placeholder="Name" class="w-full text-3xl font-bold border-b-2 border-gray-300 focus:border-blue-500 outline-none pb-1">
                <input v-model="editForm.username" type="text" placeholder="Username" class="w-full text-lg text-gray-600 border-b-2 border-gray-300 focus:border-blue-500 outline-none">
                <input v-model="editForm.email" type="email" placeholder="Email" class="w-full text-lg text-gray-600 border-b-2 border-gray-300 focus:border-blue-500 outline-none">
                <input v-model.number="editForm.age" type="number" placeholder="Age" class="w-full text-lg text-gray-600 border-b-2 border-gray-300 focus:border-blue-500 outline-none">
                <textarea v-model="editForm.bio" rows="3" placeholder="Your bio" class="w-full text-lg text-gray-700 border-2 border-gray-300 rounded-md p-2 focus:border-blue-500 outline-none"></textarea>
              </form>

              <!-- Enhanced stats with better styling and icons -->
              <div class="grid grid-cols-3 gap-6 mb-6">
                <div class="text-center bg-blue-50 rounded-xl p-4">
                  <div class="text-2xl font-bold text-blue-600">{{ profile.coursesCount || 0 }}</div>
                  <div class="text-sm text-gray-600 font-medium">Courses Enrolled</div>
                </div>
                <div class="text-center bg-green-50 rounded-xl p-4">
                  <div class="text-2xl font-bold text-green-600">{{ profile.completedCount || 0 }}</div>
                  <div class="text-sm text-gray-600 font-medium">Completed</div>
                </div>
                <div class="text-center bg-purple-50 rounded-xl p-4">
                  <div class="text-2xl font-bold text-purple-600">{{ profile.certificatesCount || 0 }}</div>
                  <div class="text-sm text-gray-600 font-medium">Certificates</div>
                </div>
              </div>

              <!-- Action Buttons -->
              <div v-if="!isEditing" class="flex gap-3">
                <button
                  v-if="isOwnProfile"
                  @click="startEditing"
                  class="px-6 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors font-medium"
                >
                  Edit Profile
                </button>
                <button
                  v-else
                  @click="toggleFollow"
                  :class="[
                    'px-6 py-3 rounded-lg transition-colors font-medium',
                    isFollowing
                      ? 'bg-gray-200 text-gray-800 hover:bg-gray-300'
                      : 'bg-blue-600 text-white hover:bg-blue-700'
                  ]"
                >
                  {{ isFollowing ? 'Unfollow' : 'Follow' }}
                </button>
                <!-- Added message button for non-own profiles -->
                <button
                  v-if="!isOwnProfile"
                  class="px-6 py-3 bg-green-600 text-white rounded-lg hover:bg-green-700 transition-colors font-medium"
                >
                  Message
                </button>
              </div>
              <div v-else class="flex gap-3">
                <button
                  @click="updateProfile"
                  :disabled="updating"
                  class="px-6 py-3 bg-green-600 text-white rounded-lg hover:bg-green-700 disabled:opacity-50 font-medium"
                >
                  {{ updating ? 'Saving...' : 'Save Changes' }}
                </button>
                <button
                  @click="cancelEditing"
                  class="px-6 py-3 bg-gray-200 text-gray-800 rounded-lg hover:bg-gray-300 font-medium"
                >
                  Cancel
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Skills Section -->
      <div class="bg-white rounded-2xl shadow-lg p-6">
        <h2 class="text-xl font-bold text-gray-900 mb-4 flex items-center">
          <svg class="w-5 h-5 mr-2 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z"></path>
          </svg>
          Skills
        </h2>
        <div v-if="!isEditing" class="space-y-3">
          <div v-for="skill in profile.skills || defaultSkills" :key="skill.name" class="flex items-center justify-between">
            <span class="text-gray-700">{{ skill.name }}</span>
            <div class="flex-1 mx-3 bg-gray-200 rounded-full h-2">
              <div
                class="bg-blue-600 h-2 rounded-full transition-all duration-300"
                :style="{ width: skill.level + '%' }"
              ></div>
            </div>
            <span class="text-sm text-gray-500">{{ skill.level }}%</span>
          </div>
        </div>
        <div v-else class="space-y-2">
          <div v-for="(skill, index) in editForm.skills" :key="index" class="flex items-center gap-2">
            <input
              v-model="skill.name"
              type="text"
              placeholder="Skill name"
              class="flex-1 px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
            <input
              v-model.number="skill.level"
              type="number"
              min="0"
              max="100"
              placeholder="Level"
              class="w-20 px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
            <button type="button" @click="removeSkill(index)" class="text-red-600 hover:text-red-800">×</button>
          </div>
          <button type="button" @click="addSkill" class="text-blue-600 hover:text-blue-800 text-sm font-medium">+ Add Skill</button>
        </div>
      </div>

      <!-- Achievements Section -->
      <div class="bg-white rounded-2xl shadow-lg p-6">
        <h2 class="text-xl font-bold text-gray-900 mb-4 flex items-center">
          <svg class="w-5 h-5 mr-2 text-yellow-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z"></path>
          </svg>
          Achievements
        </h2>
        <div class="space-y-3">
          <div v-for="achievement in profile.achievements || defaultAchievements" :key="achievement.id" class="flex items-center p-3 bg-yellow-50 rounded-lg">
            <div class="text-2xl mr-3">{{ achievement.icon }}</div>
            <div>
              <div class="font-medium text-gray-900">{{ achievement.title }}</div>
              <div class="text-sm text-gray-600">{{ achievement.description }}</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Learning Progress -->
      <div class="bg-white rounded-2xl shadow-lg p-6">
        <h2 class="text-xl font-bold text-gray-900 mb-4 flex items-center">
          <svg class="w-5 h-5 mr-2 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6"></path>
          </svg>
          Learning Progress
        </h2>
        <div class="space-y-4">
          <div class="text-center">
            <div class="text-3xl font-bold text-green-600 mb-1">{{ Math.round(learningProgress) }}%</div>
            <div class="text-sm text-gray-600">Overall Progress</div>
            <div class="w-full bg-gray-200 rounded-full h-3 mt-2">
              <div
                class="bg-green-600 h-3 rounded-full transition-all duration-500"
                :style="{ width: learningProgress + '%' }"
              ></div>
            </div>
          </div>
          <div class="text-sm text-gray-600 text-center">
            Keep up the great work! 🎯
          </div>
        </div>
      </div>

      <!-- Recent Activity -->
      <div class="bg-white rounded-2xl shadow-lg p-6">
        <h2 class="text-xl font-bold text-gray-900 mb-4 flex items-center">
          <svg class="w-5 h-5 mr-2 text-indigo-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
          </svg>
          Recent Activity
        </h2>
        <div v-if="activities.length > 0" class="space-y-4">
          <div
            v-for="activity in activities"
            :key="activity.id"
            class="flex items-start gap-4 p-4 bg-gray-50 rounded-xl hover:bg-gray-100 transition-colors"
          >
            <div class="w-3 h-3 bg-blue-600 rounded-full mt-2 flex-shrink-0"></div>
            <div class="flex-1">
              <p class="text-gray-900 font-medium">{{ activity.description }}</p>
              <p class="text-sm text-gray-600 mt-1">{{ formatDate(activity.createdAt) }}</p>
            </div>
          </div>
        </div>
        <div v-else class="text-center text-gray-600 py-12">
          <svg class="w-12 h-12 mx-auto mb-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 13V6a2 2 0 00-2-2H6a2 2 0 00-2 2v7m16 0v5a2 2 0 01-2 2H6a2 2 0 01-2-2v-5m16 0h-2M4 13h2m13-8l-4 4-6-6-4 4"></path>
          </svg>
          <p class="text-lg font-medium">No recent activity</p>
          <p class="text-sm">Start learning to see your progress here!</p>
        </div>
      </div>
    </div>

    <!-- Added avatar upload modal -->
    <div
      v-if="showAvatarModal"
      class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50"
      @click="closeAvatarModal"
    >
      <div
        class="bg-white rounded-2xl p-6 w-full max-w-md"
        @click.stop
      >
        <h3 class="text-xl font-bold mb-4">Update Profile Picture</h3>
        <div v-if="!avatarUploading" class="text-center">
          <input
            ref="avatarInput"
            type="file"
            accept="image/*"
            @change="handleAvatarUpload"
            class="hidden"
          >
          <button
            @click="$refs.avatarInput.click()"
            class="w-full px-4 py-3 border-2 border-dashed border-gray-300 rounded-lg hover:border-blue-500 transition-colors"
          >
            <svg class="w-8 h-8 mx-auto mb-2 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12"></path>
            </svg>
            <p class="text-gray-600">Click to upload image</p>
          </button>
        </div>
        <div v-else class="text-center py-8">
          <div class="animate-spin rounded-full h-10 w-10 border-b-2 border-blue-600 mx-auto"></div>
          <p class="mt-4 text-gray-600">Uploading...</p>
        </div>
        <div class="flex gap-3 mt-4">
          <button
            @click="closeAvatarModal"
            :disabled="avatarUploading"
            class="flex-1 px-4 py-2 bg-gray-200 text-gray-800 rounded-lg hover:bg-gray-300 disabled:opacity-50"
          >
            Cancel
          </button>
        </div>
      </div>
    </div>

    <!-- Added API Configuration Modal -->
    <div
      v-if="showApiConfig"
      class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50"
      @click="closeApiConfig"
    >
      <div
        class="bg-white rounded-2xl p-6 w-full max-w-md"
        @click.stop
      >
        <h3 class="text-xl font-bold mb-4">API Configuration</h3>
        <div class="space-y-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">API Base URL</label>
            <input
              v-model="apiConfig.baseUrl"
              type="text"
              placeholder="http://localhost:5000/api"
              class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">Auth Token</label>
            <input
              v-model="apiConfig.token"
              type="text"
              placeholder="Your JWT token"
              class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
          </div>
        </div>
        <div class="flex gap-3 mt-6">
          <button
            @click="saveApiConfig"
            class="flex-1 px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700"
          >
            Save & Test
          </button>
          <button
            @click="closeApiConfig"
            class="px-4 py-2 bg-gray-200 text-gray-800 rounded-lg hover:bg-gray-300"
          >
            Cancel
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed, watch, onUnmounted } from 'vue';
import { useRouter } from 'vue-router';

// Props
const props = defineProps({
  userId: {
    type: String,
    default: null
  },
  apiBaseUrl: {
    type: String,
    default: null // Made default null to use stored config
  }
})

const router = useRouter();
// Reactive data
const profile = ref({})
const activities = ref([])
const isEditing = ref(false)
const loading = ref(true)
const error = ref(null)
const updating = ref(false)
const isFollowing = ref(false)
const showAvatarModal = ref(false)
const showApiConfig = ref(false)
const avatarUploading = ref(false)
const debugInfo = ref(null)
const apiConfig = ref({
  baseUrl: '',
  token: ''
})

const defaultSkills = ref([
  { name: 'JavaScript', level: 85 },
  { name: 'Vue.js', level: 90 },
  { name: 'CSS', level: 80 },
  { name: 'Node.js', level: 75 }
])

const defaultAchievements = ref([
  { id: 1, icon: '🏆', title: 'First Course Completed', description: 'Completed your first course' },
  { id: 2, icon: '🎯', title: 'Goal Achiever', description: 'Reached learning milestone' },
  { id: 3, icon: '⭐', title: 'Top Performer', description: 'Scored 95% or higher' }
])

// Edit form
const editForm = ref({
  name: '',
  username: '',
  email: '',
  age: null,
  bio: '',
  skills: []
})

// Reactive detection for user changes
const currentUserId = ref(null)
const currentToken = ref(null)

// Storage event listener for cross-tab login detection
let storageListener = null

// Computed properties
const avatarUrl = computed(() => {
  const profileImage = profile.value.profileImage?.[0]

  // Prioritize fetching by ID if available
  if (profileImage?._id) {
    const baseUrl = (apiConfig.value.baseUrl || '').replace(/\/api\/?$/, '')
    return `${baseUrl}/api/files/${profileImage._id}`
  }

  // Fallback to path or avatar property
  const avatar = profileImage?.path || profile.value.avatar

  if (!avatar) {
    return '/placeholder.svg?height=120&width=120';
  }
  if (avatar.startsWith('http') || avatar.startsWith('blob:')) {
    return avatar;
  }
  const baseUrl = (apiConfig.value.baseUrl || '').replace(/\/api\/?$/, '');
  return `${baseUrl}${avatar.startsWith('/') ? '' : '/'}${avatar}`;
});

const isOwnProfile = computed(() => {
  // Check if viewing own profile (you'll need to implement user auth)
  return !props.userId || props.userId === getCurrentUserId()
})

const isAuthError = computed(() => {
  return error.value && (
    error.value.includes('not authenticated') ||
    error.value.includes('Authentication failed') ||
    error.value.includes('Please log in') ||
    (debugInfo.value && debugInfo.value.status === 401)
  )
})

const learningProgress = computed(() => {
  const completed = profile.value.completedCount || 0
  const total = profile.value.coursesCount || 1
  return (completed / total) * 100
})

// Methods
const fetchProfile = async () => {
  try {
    loading.value = true
    error.value = null
    debugInfo.value = null

    profile.value = {}
    activities.value = []

    let userId = props.userId
    if (!userId) {
      userId = getCurrentUserId()
      if (!userId) {
        throw new Error('User ID not found. Please log in again.')
      }
    }

    console.log('[v0] ===== PROFILE FETCH REQUEST =====')
    console.log('[v0] Using user ID:', userId)
    console.log('[v0] Previous user ID was:', currentUserId.value)

    if (currentUserId.value && currentUserId.value !== userId) {
      console.log('[v0] 🔄 USER CHANGED! Clearing cached data...')
      // Clear any cached profile data when user changes
      profile.value = {}
      activities.value = []
    }

    currentUserId.value = userId

    const baseUrl = apiConfig.value.baseUrl.replace(/\/+$/, '')
    const token = apiConfig.value.token
    const url = `${baseUrl}/users/${userId}`

    console.log('[v0] API URL:', url)
    console.log('[v0] Token present:', !!token)

    const headers = {
      'Content-Type': 'application/json'
    }

    if (token) {
      headers['Authorization'] = `Bearer ${token}`
    }

    const response = await fetch(url, {
      method: 'GET',
      headers,
      mode: 'cors'
    })

    debugInfo.value = {
      url,
      status: response.status,
      hasToken: !!token
    }

    if (!response.ok) {
      const errorText = await response.text()
      console.error('[v0] API Error:', errorText)

      if (response.status === 401) {
        throw new Error('Authentication failed. Please log in again.')
      } else if (response.status === 404) {
        throw new Error('User profile not found in database.')
      } else if (response.status === 500 && errorText.includes('Cast to ObjectId')) {
        throw new Error('Invalid user ID format. Please check authentication.')
      }

      throw new Error(`Failed to fetch profile (${response.status}): ${errorText}`)
    }

    const data = await response.json()

    console.log('[v0] ===== PROFILE DATA VERIFICATION =====')
    console.log('[v0] Requested user ID:', userId)
    console.log('[v0] Received profile data:', data)
    console.log('[v0] Profile user ID:', data.user?._id || data._id || data.id)
    console.log('[v0] Profile name:', data.user?.name || data.name)
    console.log('[v0] Profile email:', data.user?.email || data.email)

    const receivedUserId = data.user?._id || data._id || data.id
    if (receivedUserId && receivedUserId.toString() !== userId.toString()) {
      console.warn('[v0] ⚠️ WARNING: Received different user data than requested!')
      console.warn('[v0] Requested:', userId, 'Received:', receivedUserId)
    } else {
      console.log('[v0] ✅ Received correct user profile for:', userId)
    }

    const userName = data.user?.name || data.name
    const userEmail = data.user?.email || data.email

    console.log('[v0] ✅ Profile loaded for user:', userName, '(' + userEmail + ')')
    console.log('[v0] ===== END VERIFICATION =====')

    profile.value = data.user || data
    console.log('profileImage data from API:', profile.value.profileImage)

    if (!profile.value.name) profile.value.name = 'Unknown User'
    if (!profile.value.email) profile.value.email = 'No email provided'
    if (!profile.value.bio) profile.value.bio = 'No bio available'

    if (typeof profile.value.coursesCount === 'undefined') profile.value.coursesCount = 0
    if (typeof profile.value.completedCount === 'undefined') profile.value.completedCount = 0
    if (typeof profile.value.certificatesCount === 'undefined') profile.value.certificatesCount = 0

    if (profile.value.id || profile.value._id) {
      await fetchActivities()
    }

  } catch (err) {
    console.error('[v0] Profile fetch error:', err)
    error.value = err.message

    if (err.name === 'TypeError' && err.message.includes('fetch')) {
      error.value = 'Cannot connect to server. Please check API settings.'
    }
  } finally {
    loading.value = false
  }
}
const user = ref(null)
const profileImageUrl = ref(null)
const fetchActivities = async () => {
  try {
    let userId = props.userId
    if (!userId) {
      userId = getCurrentUserId()
      if (!userId) return
    }

    const baseUrl = apiConfig.value.baseUrl.replace(/\/+$/, '') // Remove trailing slashes
    const token = apiConfig.value.token
    const url = `${baseUrl}/users/${userId}`

    console.log('[v0] Fetching user profile from:', url)

    const headers = {
      'Content-Type': 'application/json'
    }

    if (token) {
      headers['Authorization'] = `Bearer ${token}`
    }

    const response = await fetch(url, {
      headers,
      mode: 'cors'
    })

    if (response.ok) {
      const data = await response.json()

      // save full user
      user.value = data

      // extract activities if exist
      activities.value = Array.isArray(data.activities) ? data.activities : []

      // extract profile image (first one)
      if (data.profileImage?.length) {
        profileImageUrl.value = `${baseUrl}${data.profileImage[0].path}`
      } else {
        profileImageUrl.value = null
      }

      console.log('[v0] User loaded:', user.value)
      console.log('[v0] Profile image:', profileImageUrl.value)
    } else {
      console.log('[v0] User fetch failed:', response.status)
      activities.value = []
      profileImageUrl.value = null
    }
  } catch (err) {
    console.error('Failed to fetch user profile:', err)
    activities.value = []
    profileImageUrl.value = null
  }
}


const startEditing = () => {
  editForm.value = {
    name: profile.value.name || '',
    username: profile.value.username || '',
    email: profile.value.email || '',
    age: profile.value.age || null,
    bio: profile.value.bio || '',
    skills: profile.value.skills ? JSON.parse(JSON.stringify(profile.value.skills)) : [...defaultSkills.value]
  }
  isEditing.value = true
}

const cancelEditing = () => {
  isEditing.value = false
}

const updateProfile = async () => {
  try {
    updating.value = true
    const userId = currentUserId.value
    if (!userId) {
      throw new Error("User ID not found to update profile.");
    }
    const baseUrl = apiConfig.value.baseUrl.replace(/\/+$/, '')
    const token = apiConfig.value.token

    const response = await fetch(`${baseUrl}/users/${userId}`, {
      method: 'PATCH',
      headers: {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(editForm.value),
      mode: 'cors'
    })

    if (!response.ok) {
      const errorText = await response.text()
      throw new Error(`Failed to update profile: ${errorText}`)
    }

    const data = await response.json()
    profile.value = data.user || data
    isEditing.value = false

  } catch (err) {
    error.value = err.message
  } finally {
    updating.value = false
  }
}

const toggleFollow = async () => {
  try {
    const baseUrl = apiConfig.value.baseUrl.replace(/\/+$/, '') // Remove trailing slashes
    const token = apiConfig.value.token
    const method = isFollowing.value ? 'DELETE' : 'POST'

    const response = await fetch(`${baseUrl}/users/${props.userId}/follow`, {
      method,
      headers: {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json'
      },
      mode: 'cors'
    })

    if (response.ok) {
      isFollowing.value = !isFollowing.value
    }
  } catch (err) {
    console.error('Failed to toggle follow:', err)
  }
}

const openAvatarUpload = () => {
  showAvatarModal.value = true
}

const closeAvatarModal = () => {
  showAvatarModal.value = false
}

const handleAvatarUpload = async (event) => {
  const file = event.target.files[0]
  if (!file) return

  avatarUploading.value = true
  error.value = null

  try {
    const formData = new FormData()
    formData.append('file', file)

    const baseUrl = apiConfig.value.baseUrl.replace(/\/+$/, '')
    const token = apiConfig.value.token

    // Step 1: Upload the file. Assuming a generic file upload endpoint.
    // This might need adjustment based on your actual backend API.
    const uploadResponse = await fetch(`${baseUrl}/files/upload`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${token}`
      },
      body: formData,
      mode: 'cors'
    })

    if (!uploadResponse.ok) {
      const errorBody = await uploadResponse.text()
      throw new Error(`Failed to upload avatar. Server responded with ${uploadResponse.status}: ${errorBody}`)
    }

    const uploadedFiles = await uploadResponse.json()
    // The signup endpoint returns the file in an array, assuming the same here.
    const newFileId = uploadedFiles[0]?._id

    if (!newFileId) {
      throw new Error('File upload did not return a valid ID.')
    }

    // Step 2: Update the user's profile with the new file ID
    const userId = currentUserId.value
    const updateUserResponse = await fetch(`${baseUrl}/users/${userId}`, {
      method: 'PATCH',
      headers: {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({ profileImage: [newFileId] })
    })

    if (!updateUserResponse.ok) {
      throw new Error('Failed to update profile with new avatar.')
    }

    const updatedUser = await updateUserResponse.json()
    profile.value = updatedUser.user || updatedUser
    closeAvatarModal()
  } catch (err) {
    error.value = err.message
    // Optionally, show an alert or toast notification
    alert(err.message)
  } finally {
    avatarUploading.value = false
  }
}

const addSkill = () => {
  editForm.value.skills.push({ name: '', level: 0 })
}

const removeSkill = (index) => {
  editForm.value.skills.splice(index, 1)
}

const formatDate = (dateString) => {
  return new Date(dateString).toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'short',
    day: 'numeric'
  })
}

const getCurrentUserId = () => {
  console.log('[v0] ===== USER ID EXTRACTION DEBUG =====')
  console.log('[v0] All localStorage contents:')
  for (let i = 0; i < localStorage.length; i++) {
    const key = localStorage.key(i)
    const value = localStorage.getItem(key)
    console.log(`[v0] ${key}:`, value)
  }

  const cachedUserId = localStorage.getItem('userId')
  if (cachedUserId) {
    console.log('[v0] Found cached user ID:', cachedUserId)
    // Don't return cached ID immediately, verify it matches current token
  }

  const tokens = ['token', 'authToken', 'accessToken']
  let extractedUserId = null

  for (const tokenKey of tokens) {
    const token = localStorage.getItem(tokenKey)
    if (token) {
      try {
        console.log(`[v0] Decoding ${tokenKey}:`, token.substring(0, 50) + '...')
        const parts = token.split('.')
        if (parts.length === 3) {
          const payload = JSON.parse(atob(parts[1]))
          console.log(`[v0] Decoded ${tokenKey} payload:`, payload)

          const tokenUserId = payload._id || payload.id || payload.userId || payload.user_id
          if (tokenUserId) {
            console.log(`[v0] Extracted user ID from ${tokenKey}:`, tokenUserId)
            extractedUserId = tokenUserId

            localStorage.setItem('userId', tokenUserId)
            break
          }
        }
      } catch (e) {
        console.log(`[v0] Failed to decode ${tokenKey}:`, e)
      }
    }
  }

  if (extractedUserId) {
    console.log('[v0] ===== FINAL USER ID:', extractedUserId, '=====')
    return extractedUserId
  }

  const directUserId = localStorage.getItem('userId') ||
                      localStorage.getItem('user_id') ||
                      localStorage.getItem('id')

  if (directUserId) {
    console.log('[v0] Using direct storage user ID:', directUserId)
    return directUserId
  }

  const userStr = localStorage.getItem('user')
  if (userStr) {
    try {
      const user = JSON.parse(userStr)
      const userObjId = user._id || user.id || user.userId
      if (userObjId) {
        console.log('[v0] Extracted user ID from user object:', userObjId)
        localStorage.setItem('userId', userObjId)
        return userObjId
      }
    } catch (e) {
      console.log('[v0] Failed to parse user object:', e)
    }
  }

  console.log('[v0] ===== NO USER ID FOUND =====')
  return null
}

const closeApiConfig = () => {
  showApiConfig.value = false
}

const saveApiConfig = () => {
  localStorage.setItem('apiBaseUrl', apiConfig.value.baseUrl)
  if (apiConfig.value.token) {
    localStorage.setItem('token', apiConfig.value.token)
  }
  closeApiConfig()
  fetchProfile()
}

const loadApiConfig = () => {
  apiConfig.value.baseUrl = localStorage.getItem('apiBaseUrl') || 'http://localhost:3000/api'

  apiConfig.value.token = localStorage.getItem('token') ||
                         localStorage.getItem('authToken') ||
                         localStorage.getItem('accessToken') || ''

  currentToken.value = apiConfig.value.token

  console.log('[v0] Loaded API config:', {
    baseUrl: apiConfig.value.baseUrl,
    hasToken: !!apiConfig.value.token
  })
}

const handleStorageChange = (event) => {
  if (event.key === 'token' || event.key === 'authToken' || event.key === 'userId') {
    console.log('[v0] Storage changed in another tab:', event.key, event.newValue)
    setTimeout(() => {
      loadApiConfig()
      fetchProfile()
    }, 100)
  }
}

// Manual refresh function for debugging
const refreshProfile = () => {
  console.log('[v0] 🔄 Manual profile refresh requested')
  // Clear cached user ID to force fresh extraction
  localStorage.removeItem('userId')
  fetchProfile()
}

// Function to clear all cached data
const clearCachedData = () => {
  console.log('[v0] 🗑️ Clearing all cached profile data')
  profile.value = {}
  activities.value = []
  currentUserId.value = null
  localStorage.removeItem('userId')
  fetchProfile()
}

const goToLogin = () => {
  router.push('/');
};

// Lifecycle
onMounted(() => {
  loadApiConfig()
  fetchProfile()

  storageListener = handleStorageChange
  window.addEventListener('storage', storageListener)

  currentUserId.value = getCurrentUserId()
  currentToken.value = localStorage.getItem('token')
})

onUnmounted(() => {
  if (storageListener) {
    window.removeEventListener('storage', storageListener)
  }
})

watch(() => getCurrentUserId(), (newUserId, oldUserId) => {
  console.log('[v0] 👤 User ID watcher triggered:', { old: oldUserId, new: newUserId })
  if (newUserId && newUserId !== oldUserId && oldUserId !== null) {
    console.log('[v0] 🔄 Different user detected, refreshing profile...')
    currentUserId.value = newUserId
    fetchProfile()
  }
}, { immediate: false })

watch(() => [localStorage.getItem('token'), localStorage.getItem('authToken')], ([newToken, newAuthToken], [oldToken, oldAuthToken]) => {
  const tokenChanged = newToken !== oldToken || newAuthToken !== oldAuthToken
  console.log('[v0] 🔑 Token watcher triggered:', {
    tokenChanged,
    hasToken: !!(newToken || newAuthToken),
    hasAuthToken: !!newAuthToken
  })

  if (tokenChanged) {
    console.log('[v0] 🔄 Authentication token changed, refreshing profile...')
    loadApiConfig()
    // Clear cached user ID to force fresh extraction from new token
    localStorage.removeItem('userId')
    fetchProfile()
  }
}, { immediate: false })
</script>

<style scoped>
/* Additional custom styles if needed */
.transition-all {
  transition: all 0.3s ease;
}

.hover\:scale-105:hover {
  transform: scale(1.05);
}
</style>
