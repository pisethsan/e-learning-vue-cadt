<template>
  <div class="space-y-6">
    <h1 class="text-2xl font-bold text-gray-800">Users</h1>

    <!-- Pagination Controls -->
    <div class="flex justify-between items-center">
      <div>
        <label class="text-sm font-medium mr-2">Items per page:</label>
        <select v-model.number="limit" @change="onLimitChange" class="border rounded px-2 py-1">
          <option :value="5">5</option>
          <option :value="10">10</option>
          <option :value="20">20</option>
        </select>
      </div>

      <div class="space-x-2">
        <button @click="prevPage" :disabled="!pagination.hasPrevPage" class="px-3 py-1 bg-pink-200 rounded hover:bg-pink-300 disabled:opacity-50">Prev</button>
        <span class="text-sm">Page {{ pagination.page }} of {{ pagination.totalPages }}</span>
        <button @click="nextPage" :disabled="!pagination.hasNextPage" class="px-3 py-1 bg-indigo-200 rounded hover:bg-indigo-300 disabled:opacity-50">Next</button>
      </div>
    </div>

    <!-- Users Table -->
    <div class="overflow-x-auto">
      <table class="min-w-full bg-white border border-gray-200 rounded shadow">
        <thead class="bg-indigo-100">
          <tr>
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
                <input v-model="editingUser.email" type="email" class="w-full px-2 py-1 border rounded" />
              </div>
              <div v-else>{{ user.email }}</div>
            </td>
            <td class="p-2 border-b">
              <div v-if="editingUserId === user._id">
                <input v-model.number="editingUser.age" type="number" class="w-full px-2 py-1 border rounded" />
              </div>
              <div v-else>{{ user.age }}</div>
            </td>
            <td class="p-2 border-b">
              <div v-if="editingUserId === user._id">
                <select v-model="editingUser.role" class="w-full px-2 py-1 border rounded">
                  <option value="user">user</option>
                  <option value="admin">admin</option>
                  <option value="editor">editor</option>
                </select>
              </div>
              <div v-else class="capitalize">
                <span :class="[
                  'px-2 py-1 rounded text-xs font-semibold',
                  user.role === 'admin' ? 'bg-red-100 text-red-700' :
                  user.role === 'editor' ? 'bg-yellow-100 text-yellow-800' :
                  'bg-green-100 text-green-800']">
                  {{ user.role }}
                </span>
              </div>
            </td>
            <td class="p-2 border-b space-x-2">
              <div v-if="editingUserId === user._id">
                <button @click="saveEditUser" class="px-2 py-1 bg-green-500 text-white rounded hover:bg-green-600">Save</button>
                <button @click="cancelEdit" class="px-2 py-1 bg-gray-500 text-white rounded hover:bg-gray-600">Cancel</button>
              </div>
              <div v-else>
                <button @click="startEditUser(user)" class="px-2 py-1 bg-blue-500 text-white rounded hover:bg-blue-600 mr-2">Edit</button>
                <button @click="deleteUser(user._id)" class="px-2 py-1 bg-red-500 text-white rounded hover:bg-red-600">Delete</button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
import axios from 'axios';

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
        hasPrevPage: false
      },
      editingUser: {},
      editingUserId: null,
      errorMessage: ''
    };
  },
  mounted() {
    this.fetchUsers();
  },
  methods: {
    async fetchUsers() {
      const token = localStorage.getItem('token');
      try {
        const { data } = await axios.get(`${import.meta.env.VITE_API_BASE_URL}/api/users`, {
          params: { page: this.page, limit: this.limit },
          headers: { Authorization: `Bearer ${token}` }
        });
        this.users = data.docs;
        this.pagination = {
          page: data.page,
          totalPages: data.totalPages,
          hasNextPage: data.hasNextPage,
          hasPrevPage: data.hasPrevPage
        };
      } catch (error) {
        console.error('Error fetching users:', error);
      }
    },
    nextPage() {
      if (this.pagination.hasNextPage) {
        this.page++;
        this.fetchUsers();
      }
    },
    prevPage() {
      if (this.pagination.hasPrevPage) {
        this.page--;
        this.fetchUsers();
      }
    },
    onLimitChange() {
      this.page = 1;
      this.fetchUsers();
    },
    startEditUser(user) {
      this.editingUserId = user._id;
      this.editingUser = { ...user };
    },
    cancelEdit() {
      this.editingUserId = null;
      this.editingUser = {};
    },
    async saveEditUser() {
      this.errorMessage = '';
      try {
        const token = localStorage.getItem('token');
        await axios.patch(`${import.meta.env.VITE_API_BASE_URL}/api/users/${this.editingUserId}`, this.editingUser, {
          headers: { Authorization: `Bearer ${token}` }
        });
        this.editingUserId = null;
        this.editingUser = {};
        await this.fetchUsers();
      } catch (err) {
        this.errorMessage = err.response?.data?.message || 'Failed to edit user';
      }
    },
    async deleteUser(userId) {
      if (confirm('Are you sure you want to delete this user?')) {
        try {
          const token = localStorage.getItem('token');
          await axios.delete(`${import.meta.env.VITE_API_BASE_URL}/api/users/${userId}`, {
            headers: { Authorization: `Bearer ${token}` }
          });
          await this.fetchUsers();
        } catch (err) {
          this.errorMessage = err.response?.data?.message || 'Failed to delete user';
        }
      }
    }
  }
};
</script>
