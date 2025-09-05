<template>
  <div class="space-y-6">
    <h1 class="text-2xl font-bold text-gray-800">Users</h1>

    <!-- Pagination Controls -->
    <div class="flex justify-between items-center">
      <div class="flex items-center gap-4">
        <button
          @click="openAddModal"
          class="px-4 py-2 bg-green-500 text-white rounded hover:bg-green-600"
        >
          Add New User
        </button>
        <div>
          <label class="text-sm font-medium mr-2">Items per page:</label>
          <select v-model.number="limit" @change="onLimitChange" class="border rounded px-2 py-1">
            <option :value="5">5</option>
            <option :value="10">10</option>
            <option :value="20">20</option>
          </select>
        </div>
      </div>

      <div class="space-x-2">
        <button
          @click="prevPage"
          :disabled="!pagination.hasPrevPage"
          class="px-3 py-1 bg-pink-200 rounded hover:bg-pink-300 disabled:opacity-50"
        >
          Prev
        </button>
        <span class="text-sm">Page {{ pagination.page }} of {{ pagination.totalPages }}</span>
        <button
          @click="nextPage"
          :disabled="!pagination.hasNextPage"
          class="px-3 py-1 bg-indigo-200 rounded hover:bg-indigo-300 disabled:opacity-50"
        >
          Next
        </button>
      </div>
    </div>

    <!-- Users Table -->
    <div class="overflow-x-auto">
      <table class="min-w-full bg-white border border-gray-200 rounded shadow">
        <thead class="bg-indigo-100">
          <tr>
            <th class="text-left p-2 border-b">Profile Image</th>
            <th class="text-left p-2 border-b">Name</th>
            <th class="text-left p-2 border-b">Username</th>
            <th class="text-left p-2 border-b">Email</th>
            <th class="text-left p-2 border-b">Age</th>
            <th class="text-left p-2 border-b">Role</th>
            <th class="text-left p-2 border-b">Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="user in users" :key="user._id" class="hover:bg-gray-50">
            <td class="p-2 border-b">
              <div class="relative w-10 h-10">
                <img
                  v-if="profileImageUrl(user.profileImage)"
                  :src="profileImageUrl(user.profileImage)"
                  :alt="user.name"
                  class="w-10 h-10 rounded-full object-cover"
                />
                <div
                  v-else
                  class="w-10 h-10 rounded-full bg-gray-200 flex items-center justify-center text-gray-500 text-xs"
                >
                  N/A
                </div>
                <button
                  v-if="editingUserId === user._id"
                  @click="openUpdateAvatarModal(user)"
                  class="absolute bottom-0 right-0 bg-blue-600 text-white p-1 rounded-full hover:bg-blue-700 transition-colors shadow-md"
                >
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    class="h-3 w-3"
                    viewBox="0 0 20 20"
                    fill="currentColor"
                  >
                    <path
                      d="M13.586 3.586a2 2 0 112.828 2.828l-.793.793-2.828-2.828.793-.793zM11.379 5.793L3 14.172V17h2.828l8.38-8.379-2.83-2.828z"
                    />
                  </svg>
                </button>
              </div>
            </td>
            <td class="p-2 border-b">
              <div v-if="editingUserId === user._id">
                <input v-model="editingUser.name" class="w-full px-2 py-1 border rounded" />
              </div>
              <div v-else>{{ user.name }}</div>
            </td>
            <td class="p-2 border-b">
              <div v-if="editingUserId === user._id">
                <input v-model="editingUser.username" class="w-full px-2 py-1 border rounded" />
              </div>
              <div v-else>{{ user.username }}</div>
            </td>
            <td class="p-2 border-b">
              <div v-if="editingUserId === user._id">
                <input
                  v-model="editingUser.email"
                  type="email"
                  class="w-full px-2 py-1 border rounded"
                />
              </div>
              <div v-else>{{ user.email }}</div>
            </td>
            <td class="p-2 border-b">
              <div v-if="editingUserId === user._id">
                <input
                  v-model.number="editingUser.age"
                  type="number"
                  class="w-full px-2 py-1 border rounded"
                />
              </div>
              <div v-else>{{ user.age }}</div>
            </td>
            <td class="p-2 border-b">
              <div v-if="editingUserId === user._id">
                <select v-model="editingUser.role" class="w-full px-2 py-1 border rounded">
                  <option value="user">User</option>
                  <option value="member">Member</option>
                  <option value="admin">Admin</option>
                  <option value="editor">Editor</option>
                </select>
              </div>
              <div v-else class="capitalize">
                <span
                  :class="[
                    'px-2 py-1 rounded text-xs font-semibold',
                    user.role === 'admin'
                      ? 'bg-red-100 text-red-700'
                      : user.role === 'editor'
                        ? 'bg-yellow-100 text-yellow-800'
                        : 'bg-green-100 text-green-800',
                  ]"
                >
                  {{ user.role }}
                </span>
              </div>
            </td>
            <td class="p-2 border-b space-x-2">
              <div v-if="editingUserId === user._id">
                <button
                  @click="saveEditUser"
                  class="px-2 py-1 bg-green-500 text-white rounded hover:bg-green-600"
                >
                  Save
                </button>
                <button
                  @click="cancelEdit"
                  class="px-2 py-1 bg-gray-500 text-white rounded hover:bg-gray-600"
                >
                  Cancel
                </button>
              </div>
              <div v-else>
                <button
                  @click="startEditUser(user)"
                  class="px-2 py-1 bg-blue-500 text-white rounded hover:bg-blue-600 mr-2"
                >
                  Edit
                </button>
                <button
                  @click="deleteUser(user._id)"
                  class="px-2 py-1 bg-red-500 text-white rounded hover:bg-red-600"
                >
                  Delete
                </button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Update Avatar Modal -->
    <div
      v-if="showUpdateAvatarModal"
      class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50"
      @click="closeUpdateAvatarModal"
    >
      <div class="bg-white rounded-2xl p-6 w-full max-w-md" @click.stop>
        <h3 class="text-xl font-bold mb-4">
          Update Profile Picture for {{ updatingAvatarForUser.name }}
        </h3>
        <div v-if="!avatarUploading" class="text-center">
          <input
            ref="avatarInput"
            type="file"
            accept="image/*"
            @change="handleAvatarUpdate"
            class="hidden"
          />
          <button
            @click="$refs.avatarInput.click()"
            class="w-full px-4 py-3 border-2 border-dashed border-gray-300 rounded-lg hover:border-blue-500 transition-colors"
          >
            <svg
              class="w-8 h-8 mx-auto mb-2 text-gray-400"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12"
              ></path>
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
            @click="closeUpdateAvatarModal"
            :disabled="avatarUploading"
            class="w-full px-4 py-2 bg-gray-200 text-gray-800 rounded-lg hover:bg-gray-300 disabled:opacity-50"
          >
            Cancel
          </button>
        </div>
      </div>
    </div>

    <!-- Add User Modal -->
    <div
      v-if="showAddModal"
      class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50"
      @click="closeAddModal"
    >
      <div
        class="bg-white rounded-2xl p-6 w-full max-w-lg max-h-[90vh] overflow-y-auto"
        @click.stop
      >
        <h3 class="text-2xl font-bold mb-6 text-gray-900">Add New User</h3>
        <form @submit.prevent="addNewUser" class="space-y-4">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Name</label>
            <input
              v-model="newUser.name"
              type="text"
              required
              class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Username</label>
            <input
              v-model="newUser.username"
              type="text"
              required
              class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Email</label>
            <input
              v-model="newUser.email"
              type="email"
              required
              class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Password</label>
            <input
              v-model="newUser.password"
              type="password"
              required
              class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Age</label>
            <input
              v-model.number="newUser.age"
              type="number"
              required
              class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Role</label>
            <select
              v-model="newUser.role"
              class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
            >
              <option value="member">Member</option>
              <option value="user">User</option>
              <option value="admin">Admin</option>
              <option value="editor">Editor</option>
            </select>
          </div>
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Profile Image</label>
            <input
              type="file"
              @change="handleFileChange"
              class="w-full text-sm text-gray-500 file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-sm file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100"
            />
          </div>
          <div class="flex gap-3 pt-4">
            <button
              type="submit"
              class="flex-1 px-6 py-3 bg-green-600 text-white rounded-lg hover:bg-green-700 font-medium"
            >
              Add User
            </button>
            <button
              type="button"
              @click="closeAddModal"
              class="px-6 py-3 bg-gray-200 text-gray-800 rounded-lg hover:bg-gray-300 font-medium"
            >
              Cancel
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'UsersView',
  data() {
    return {
      users: [],
      page: 1,
      limit: 10,
      pagination: {
        page: 1,
        totalPages: 1,
        hasNextPage: false,
        hasPrevPage: false,
      },
      editingUser: {},
      editingUserId: null,
      errorMessage: '',
      showAddModal: false,
      showUpdateAvatarModal: false,
      updatingAvatarForUser: null,
      avatarUploading: false,
      newUser: {
        name: '',
        username: '',
        email: '',
        password: '',
        age: null,
        role: 'member',
        profileImage: null,
      },
    }
  },
  mounted() {
    this.fetchUsers()
  },
  methods: {
    async fetchUsers() {
      const token = localStorage.getItem('token')
      try {
        const { data } = await axios.get(`${import.meta.env.VITE_API_BASE_URL}/api/users`, {
          params: { page: this.page, limit: this.limit, populate: 'profileImage' },
          headers: { Authorization: `Bearer ${token}` },
        })
        console.log('users with image:', data.docs)
        this.users = data.docs
        this.pagination = {
          page: data.page,
          totalPages: data.totalPages,
          hasNextPage: data.hasNextPage,
          hasPrevPage: data.hasPrevPage,
        }
      } catch (error) {
        console.error('Error fetching users:', error)
      }
    },
    profileImageUrl(profileImages) {
      if (profileImages && profileImages.length > 0 && profileImages[0]._id) {
        return `${import.meta.env.VITE_API_BASE_URL}/api/files/${profileImages[0]._id}`
      }
      console.log('profileImages:', profileImages)
      return ''
    },
    nextPage() {
      if (this.pagination.hasNextPage) {
        this.page++
        this.fetchUsers()
      }
    },
    prevPage() {
      if (this.pagination.hasPrevPage) {
        this.page--
        this.fetchUsers()
      }
    },
    onLimitChange() {
      this.page = 1
      this.fetchUsers()
    },
    startEditUser(user) {
      this.editingUserId = user._id
      this.editingUser = { ...user }
    },
    cancelEdit() {
      this.editingUserId = null
      this.editingUser = {}
    },
    async saveEditUser() {
      this.errorMessage = ''
      try {
        const token = localStorage.getItem('token')
        await axios.patch(
          `${import.meta.env.VITE_API_BASE_URL}/api/users/${this.editingUserId}`,
          this.editingUser,
          {
            headers: { Authorization: `Bearer ${token}` },
          },
        )
        this.editingUserId = null
        this.editingUser = {}
        await this.fetchUsers()
      } catch (err) {
        this.errorMessage = err.response?.data?.message || 'Failed to edit user'
      }
    },
    async deleteUser(userId) {
      if (confirm('Are you sure you want to delete this user?')) {
        try {
          const token = localStorage.getItem('token')
          await axios.delete(`${import.meta.env.VITE_API_BASE_URL}/api/users/${userId}`, {
            headers: { Authorization: `Bearer ${token}` },
          })
          await this.fetchUsers()
        } catch (err) {
          this.errorMessage = err.response?.data?.message || 'Failed to delete user'
        }
      }
    },
    openAddModal() {
      this.showAddModal = true
      this.newUser = {
        name: '',
        username: '',
        email: '',
        password: '',
        age: null,
        role: 'member',
        profileImage: null,
      }
    },
    closeAddModal() {
      this.showAddModal = false
    },
    handleFileChange(event) {
      this.newUser.profileImage = event.target.files[0]
    },
    async addNewUser() {
      this.errorMessage = ''
      const formData = new FormData()
      formData.append('name', this.newUser.name)
      formData.append('username', this.newUser.username)
      formData.append('email', this.newUser.email)
      formData.append('password', this.newUser.password)
      formData.append('age', this.newUser.age)
      formData.append('role', this.newUser.role)
      if (this.newUser.profileImage) {
        formData.append('file', this.newUser.profileImage)
      }

      try {
        const token = localStorage.getItem('token')
        await axios.post(`${import.meta.env.VITE_API_BASE_URL}/api/auth/sign-up`, formData, {
          headers: { Authorization: `Bearer ${token}` },
        })
        this.closeAddModal()
        await this.fetchUsers()
      } catch (err) {
        this.errorMessage = err.response?.data?.message || 'Failed to add user'
        alert(this.errorMessage)
      }
    },
    openUpdateAvatarModal(user) {
      this.updatingAvatarForUser = user
      this.showUpdateAvatarModal = true
    },
    closeUpdateAvatarModal() {
      this.showUpdateAvatarModal = false
      this.updatingAvatarForUser = null
      this.avatarUploading = false
      if (this.$refs.avatarInput) {
        this.$refs.avatarInput.value = ''
      }
    },
    async handleAvatarUpdate(event) {
      const file = event.target.files[0]
      if (!file || !this.updatingAvatarForUser) return

      this.avatarUploading = true
      this.errorMessage = ''

      try {
        const formData = new FormData()
        formData.append('file', file)

        const token = localStorage.getItem('token')
        const headers = { Authorization: `Bearer ${token}` }

        const uploadResponse = await axios.post(
          `${import.meta.env.VITE_API_BASE_URL}/api/users`,
          formData,
          { headers },
        )

        // Handle both single object and array response from the server
        const uploadedFile = Array.isArray(uploadResponse.data)
          ? uploadResponse.data[0]
          : uploadResponse.data
        const newFileId = uploadedFile?._id
        if (!newFileId) {
          throw new Error(
            'File upload did not return a valid ID. Response: ' +
              JSON.stringify(uploadResponse.data),
          )
        }

        const userId = this.updatingAvatarForUser._id
        await axios.patch(
          `${import.meta.env.VITE_API_BASE_URL}/api/files/${userId}`,
          { profileImage: [newFileId] },
          { headers },
        )

        this.closeUpdateAvatarModal()
        await this.fetchUsers()
      } catch (err) {
        this.errorMessage = err.response?.data?.message || 'Failed to update avatar.'
        alert(this.errorMessage)
      } finally {
        this.avatarUploading = false
      }
    },
  },
}
</script>
