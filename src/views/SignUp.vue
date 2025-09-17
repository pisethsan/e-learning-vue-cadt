<template>
  <!-- Main container with a vibrant gradient background -->
  <div
    class="min-h-screen flex items-center justify-center bg-gradient-to-br from-indigo-50 via-purple-50 to-pink-50"
  >
    <!-- Card container for the form, with rounded corners and a subtle shadow -->
    <div
      class="bg-white rounded-3xl shadow-xl p-8 w-full max-w-md transform transition-all hover:scale-[1.01] duration-300"
    >
      <h2
        class="text-4xl font-extrabold text-center mb-6 text-transparent bg-clip-text bg-gradient-to-r from-purple-600 to-pink-500"
      >
        Create Your Account
      </h2>

      <!-- Message display area for success or error feedback -->
      <div
        v-if="message"
        :class="[
          'py-3 px-6 rounded-lg mb-4 text-center text-sm font-semibold transition-all duration-300',
          isSuccess ? 'bg-green-100 text-green-700' : 'bg-red-100 text-red-700',
        ]"
      >
        {{ message }}
      </div>

      <form @submit.prevent="handleSignup" class="space-y-6">
        <!-- Full Name Input -->
        <div>
          <label class="block text-sm font-medium text-gray-700">Full Name</label>
          <input
            v-model="name"
            type="text"
            required
            class="w-full mt-1 px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-purple-300 focus:outline-none transition-all duration-200"
          />
        </div>

        <!-- Username Input -->
        <div>
          <label class="block text-sm font-medium text-gray-700">Username</label>
          <input
            v-model="username"
            type="text"
            required
            class="w-full mt-1 px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-purple-300 focus:outline-none transition-all duration-200"
          />
        </div>

        <!-- Email Input -->
        <div>
          <label class="block text-sm font-medium text-gray-700">Email</label>
          <input
            v-model="email"
            type="email"
            required
            class="w-full mt-1 px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-pink-300 focus:outline-none transition-all duration-200"
          />
        </div>

        <!-- Age Input -->
        <div>
          <label class="block text-sm font-medium text-gray-700">Age</label>
          <input
            v-model="age"
            type="number"
            min="1"
            required
            class="w-full mt-1 px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-300 focus:outline-none transition-all duration-200"
          />
        </div>

        <!-- Role Dropdown -->
        <div>
          <label class="block text-sm font-medium text-gray-700">Role</label>
          <select
            v-model="role"
            class="w-full mt-1 px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-300 focus:outline-none transition-all duration-200"
          >
            <option value="member">member</option>
            <option value="admin">admin</option>
            <option value="editor">editor</option>
          </select>
        </div>

        <!-- Password Input -->
        <div>
          <label class="block text-sm font-medium text-gray-700">Password</label>
          <input
            v-model="password"
            type="password"
            required
            class="w-full mt-1 px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-pink-300 focus:outline-none transition-all duration-200"
          />
        </div>

        <!-- Submit button with a beautiful gradient and hover effect -->
        <button
          type="submit"
          class="w-full bg-gradient-to-r from-purple-500 to-pink-500 text-white py-3 rounded-lg font-bold shadow-lg transform hover:scale-105 hover:shadow-xl transition-all duration-300"
        >
          Sign Up
        </button>
      </form>

      <p class="text-sm text-center mt-6 text-gray-600">
        Already have an account?
        <router-link to="/" class="text-indigo-600 font-bold hover:underline"
          >Login here</router-link
        >
      </p>
    </div>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'SignUpView',
  data() {
    return {
      name: '',
      username: '',
      email: '',
      age: '',
      role: 'member',
      password: '',
      message: '',
      isSuccess: false,
    }
  },
  methods: {
    async handleSignup() {
      // Clear previous messages
      this.message = ''
      this.isSuccess = false

      try {
        // Create a FormData object to send both text and file data
        const userData = {
          name: this.name,
          username: this.username,
          email: this.email,
          age: this.age,
          role: this.role,
          password: this.password,
        }

        // Send the FormData object to the new authentication endpoint
        await axios.post('http://localhost:3000/api/auth/sign-up', userData, {
          headers: {
            'Content-Type': 'application/json',
          },
        })
        // Display success message
        this.isSuccess = true
        this.message = 'Account created successfully. Please login.'

        // Clear the form fields after successful submission
        this.name = ''
        this.username = ''
        this.email = ''
        this.age = ''
        this.role = 'member'
        this.password = ''

        // Optionally, redirect to the login page after a short delay
        setTimeout(() => {
          if (this.$route.query.from === 'users') {
            this.$router.push('/users');
          } else {
            this.$router.push('/');
          }
        }, 2000)
      } catch (err) {
        console.error(err)
        const msg = err.response?.data?.message || 'Sign up failed'
        this.isSuccess = false
        this.message = msg
      }
    },
  },
}
</script>
