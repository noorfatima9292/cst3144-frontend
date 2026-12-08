<script setup>
import { computed, reactive, ref, onMounted, watch } from 'vue'

const lessons = ref([])
const teacherList = ref([])
const searchResults = ref([])

const loading = ref(true)
const loadError = ref('')

// Load lessons from the backend
onMounted(() => {
  Promise.all([
    fetch('https://cst3144-m01088037.onrender.com/lessons'),
    fetch('https://cst3144-m01088037.onrender.com/teachers')
  ])
    .then(async ([lessonResponse, teacherResponse]) => {
      if (!lessonResponse.ok || !teacherResponse.ok) {
        throw new Error('Failed to load lessons or teachers')
      }

      return Promise.all([
        lessonResponse.json(),
        teacherResponse.json()
      ])
    })
    .then(([lessonData, teacherData]) => {
      teacherList.value = teacherData

      lessons.value = lessonData.map(lesson => {
        const teacherIds = (lesson.teacherIds || []).map(String)

        const lessonTeachers = teacherData.filter(teacher =>
          teacherIds.includes(String(teacher._id))
        )

        return {
          id: lesson._id,
          topic: lesson.topic,
          location: lesson.location,
          price: lesson.price,
          space: lesson.space,
          teacherIds: teacherIds,
          teacher: lessonTeachers
            .map(teacher => `${teacher.firstName} ${teacher.lastName}`)
            .join(', '),
          enrolled: 0
        }
      })

      searchResults.value = lessons.value
      loading.value = false
    })
    .catch(error => {
      loadError.value = error.message
      loading.value = false
    })
})

const cart = reactive({})
const searchQuery = ref('')
const selectedTeacher = ref('all')
const sortBy = ref('topic')
const sortDirection = ref('asc')
const showCart = ref(false)

let searchRequest = 0

watch(searchQuery, (query) => {
  const currentRequest = ++searchRequest

  if (!query.trim()) {
    searchResults.value = lessons.value
    return
  }

  fetch(
    `https://cst3144-m01088037.onrender.com/lessons/search?q=${encodeURIComponent(query.trim())}`
  )
    .then(response => {
      if (!response.ok) {
        throw new Error('Failed to search lessons')
      }

      return response.json()
    })
    .then(data => {
      if (currentRequest === searchRequest) {
        const matchingIds = new Set(
          data.map(lesson => String(lesson._id))
        )

        searchResults.value = lessons.value.filter(lesson =>
          matchingIds.has(lesson.id)
        )
      }
    })
    .catch(error => {
      if (currentRequest === searchRequest) {
        searchResults.value = []
      }

      console.error('Error searching lessons:', error)
    })
})

const customerFirstName = ref('')
const customerLastName = ref('')
const customerEmail = ref('')
const customerPhone = ref('')
const specialRequirements = ref('')

const errorMessage = ref('')
const orderConfirmed = ref(false)

const confirmedName = ref('')
const confirmedEmail = ref('')
const confirmedPhone = ref('')
const confirmedRequirements = ref('')
const confirmedItems = ref([])
const confirmedTotal = ref(0)

const teachers = computed(() => teacherList.value)

// Search by subject, location, teacher, price or remaining spaces.
const filteredLessons = computed(() => {
  return searchResults.value.filter(lesson => {
    return (
      selectedTeacher.value === 'all' ||
      lesson.teacherIds.includes(selectedTeacher.value)
    )
  })
})

// Sort the filtered lessons.
const sortedLessons = computed(() => {
  const result = [...filteredLessons.value]

  result.sort((a, b) => {
    const first = a[sortBy.value]
    const second = b[sortBy.value]

    const comparison =
      typeof first === 'number'
        ? first - second
        : String(first).localeCompare(String(second), undefined, {
            sensitivity: 'base',
            numeric: true
          })

    return sortDirection.value === 'asc' ? comparison : -comparison
  })

  return result
})

const cartItems = computed(() =>
  Object.values(cart).map(item => ({
    ...item,
    subtotal: item.price * item.quantity
  }))
)

const cartCount = computed(() =>
  cartItems.value.reduce((total, item) => total + item.quantity, 0)
)

const cartTotal = computed(() =>
  cartItems.value.reduce((total, item) => total + item.subtotal, 0)
)

const validFirstName = computed(() =>
  /^[A-Za-z]+(?:[ '-][A-Za-z]+)*$/.test(customerFirstName.value.trim())
)

const validLastName = computed(() =>
  /^[A-Za-z]+(?:[ '-][A-Za-z]+)*$/.test(customerLastName.value.trim())
)

const validEmail = computed(() =>
  !customerEmail.value.trim() ||
  /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(customerEmail.value.trim())
)

const validPhone = computed(() =>
  /^[0-9]{7,15}$/.test(customerPhone.value.trim())
)

const validCheckout = computed(() =>
  cartCount.value > 0 &&
  validFirstName.value &&
  validLastName.value &&
  validEmail.value &&
  validPhone.value
)

function formatPrice(value) {
  return Number(value).toFixed(2)
}

function addToCart(lesson) {
  errorMessage.value = ''

  if (lesson.space <= 0) return

  if (cart[lesson.id]) {
    cart[lesson.id].quantity++
  } else {
    cart[lesson.id] = {
      id: lesson.id,
      topic: lesson.topic,
      location: lesson.location,
      price: lesson.price,
      teacher: lesson.teacher,
      quantity: 1
    }
  }

  lesson.space--
}

function removeFromCart(id) {
  errorMessage.value = ''

  const item = cart[id]
  const lesson = lessons.value.find(entry => entry.id === id)

  if (!item || !lesson) return

  lesson.space += item.quantity
  delete cart[id]

  if (cartCount.value === 0) {
    showCart.value = false
  }
}

function toggleCart() {
  if (cartCount.value === 0) return

  errorMessage.value = ''
  showCart.value = !showCart.value
}


async function checkout() {
  errorMessage.value = ''

  if (cartCount.value === 0) {
    errorMessage.value = 'Your cart is empty.'
    return
  }

  if (!validFirstName.value || !validLastName.value) {
    errorMessage.value = 'Please enter valid first and last names.'
    return
  }

  if (!validPhone.value) {
    errorMessage.value = 'Please enter a valid phone number.'
    return
  }

  if (!validCheckout.value) return

  const bookingItems = cartItems.value.map(item => ({ ...item }))
  const updatedItems = []

  try {
    // Update available spaces using PUT.
    for (const item of bookingItems) {
      const response = await fetch(
        `https://cst3144-m01088037.onrender.com/lessons/${item.id}`,
        {
          method: 'PUT',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({
            spaceChange: -item.quantity
          })
        }
      )

      const result = await response.json()

      if (!response.ok) {
        throw new Error(
          result.message || 'Failed to update lesson spaces.'
        )
      }

      updatedItems.push(item)
    }

    // Save the order using POST.
    const response = await fetch('https://cst3144-m01088037.onrender.com/orders', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        name: `${customerFirstName.value.trim()} ${customerLastName.value.trim()}`,
        phone: customerPhone.value.trim(),
        email: customerEmail.value.trim(),
        specialRequirements: specialRequirements.value.trim(),
        lessons: bookingItems.map(item => ({
          lessonId: item.id,
          numberOfSpaces: item.quantity
        }))
      })
    })

    const result = await response.json()

    if (!response.ok) {
      throw new Error(
        result.message || 'Failed to save booking.'
      )
    }

  } catch (error) {
    // Restore spaces if the order could not be saved.
    for (const item of updatedItems.reverse()) {
      try {
        const response = await fetch(
          `https://cst3144-m01088037.onrender.com/lessons/${item.id}`,
          {
            method: 'PUT',
            headers: {
              'Content-Type': 'application/json'
            },
            body: JSON.stringify({
              spaceChange: item.quantity
            })
          }
        )

        if (!response.ok) {
          console.error('Could not restore spaces for:', item.topic)
        }
      } catch (restoreError) {
        console.error('Error restoring lesson spaces:', restoreError)
      }
    }

    errorMessage.value = error.message
    return
  }

  confirmedName.value =
    `${customerFirstName.value.trim()} ${customerLastName.value.trim()}`

  confirmedEmail.value = customerEmail.value.trim()
  confirmedPhone.value = customerPhone.value.trim()
  confirmedRequirements.value = specialRequirements.value.trim()

  confirmedItems.value = bookingItems
  confirmedTotal.value = bookingItems.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  )

  orderConfirmed.value = true

  Object.keys(cart).forEach(id => delete cart[id])

  customerFirstName.value = ''
  customerLastName.value = ''
  customerEmail.value = ''
  customerPhone.value = ''
  specialRequirements.value = ''

  showCart.value = false
}


function startNewOrder() {
  orderConfirmed.value = false
  confirmedName.value = ''
  confirmedEmail.value = ''
  confirmedPhone.value = ''
  confirmedRequirements.value = ''
  confirmedItems.value = []
  confirmedTotal.value = 0
  errorMessage.value = ''
}

function getLessonImage(topic) {
  const images = {
    mathematics: 'mathematics.jpg',
    english: 'english.jpg',
    science: 'science.jpg',
    'web development': 'web-development.jpg',
    programming: 'programming.jpg',
    'database design': 'database-design.jpg',
    networking: 'networking.jpg',
    cybersecurity: 'cybersecurity.jpg',
    'artificial intelligence': 'artificial-intelligence.jpg',
    'data science': 'data-science.jpg'
  }

  const filename = images[topic.toLowerCase()]

  return filename
    ? `https://cst3144-m01088037.onrender.com/images/${filename}`
    : ''
}

</script>

<template>
  <main class="app">
    <header class="site-header">
      <div>
        <h1>Lesson Booking</h1>
        <p>Search, compare and book available lessons.</p>
      </div>

      <button
        type="button"
        :disabled="cartCount === 0"
        @click="toggleCart"
      >
        {{ showCart ? 'View Lessons' : `Shopping Cart (${cartCount})` }}
      </button>
    </header>


    <section v-if="orderConfirmed" class="panel">
  <h2>Booking Confirmation</h2>

  <p>
    Thank you, {{ confirmedName }}. Your booking demonstration has been completed.
  </p>

  <div class="confirmation-details">
    <h3>Customer Details</h3>
    <p><strong>Name:</strong> {{ confirmedName }}</p>
    <p><strong>Email:</strong> {{ confirmedEmail }}</p>
    <p><strong>Mobile:</strong> {{ confirmedPhone }}</p>

    <div v-if="confirmedRequirements">
      <strong>Additional information:</strong>
      <p>{{ confirmedRequirements }}</p>
    </div>

    <h3>Booking Details</h3>

    <div v-for="item in confirmedItems" :key="item.id">
      <p>
        <strong>{{ item.topic }}</strong> — {{ item.teacher }}
      </p>
      <p>{{ item.location }} · Quantity: {{ item.quantity }}</p>
      <p>Subtotal: AED {{ formatPrice(item.subtotal) }}</p>
    </div>

    <h3>Total: AED {{ formatPrice(confirmedTotal) }}</h3>
  </div>

  <p class="notice">
    Your booking has been successfully saved.
  </p>

  <button type="button" @click="startNewOrder">
    Return to Lessons
  </button>
</section>

    <section v-else-if="showCart" class="panel">
      <h2>Shopping Cart</h2>

      <p v-if="cartItems.length === 0">Your cart is empty.</p>

      <template v-else>
        <article
          v-for="item in cartItems"
          :key="item.id"
          class="cart-item"
        >
          <div>
            <h3>{{ item.topic }}</h3>
            <p>Location: {{ item.location }}</p>
            <p>Teacher: {{ item.teacher }}</p>
            <p>Price per space: AED {{ formatPrice(item.price) }}</p>
            <p>Quantity: {{ item.quantity }}</p>
            <p>Subtotal: AED {{ formatPrice(item.subtotal) }}</p>
          </div>

          <button
            type="button"
            class="remove-button"
            @click="removeFromCart(item.id)"
          >
            Remove
          </button>
        </article>

        <h3 class="total">Total: AED {{ formatPrice(cartTotal) }}</h3>

        <form class="checkout-form" @submit.prevent="checkout" novalidate>
  <h2>Complete Your Booking</h2>
  <p class="form-intro">
    Enter your contact details to complete your lesson booking.
  </p>

  <div class="form-section">
    <h3>Personal Details</h3>

    <div class="form-row">
      <div class="form-field">
        <label for="first-name">First name *</label>
        <input
          id="first-name"
          v-model.trim="customerFirstName"
          type="text"
          autocomplete="given-name"
          maxlength="60"
          required
          @input="customerFirstName = customerFirstName.replace(/[^A-Za-z '-]/g, '')"
          :aria-invalid="customerFirstName.length > 0 && !validFirstName"
        />
        <p v-if="customerFirstName && !validFirstName" class="field-error">
          Enter a valid first name.
        </p>
      </div>

      <div class="form-field">
        <label for="last-name">Last name *</label>
        <input
          id="last-name"
          v-model.trim="customerLastName"
          type="text"
          autocomplete="family-name"
          maxlength="60"
          required
          @input="customerLastName = customerLastName.replace(/[^A-Za-z '-]/g, '')"
          :aria-invalid="customerLastName.length > 0 && !validLastName"
        />
        <p v-if="customerLastName && !validLastName" class="field-error">
          Enter a valid last name.
        </p>
      </div>
    </div>
  </div>

  <div class="form-section">
    <h3>Contact Details</h3>

    <div class="form-field">
      <label for="customer-email">Email address (optional)</label>
      <input
        id="customer-email"
        v-model.trim="customerEmail"
        type="email"
        autocomplete="email"
        maxlength="254"
        placeholder="name@example.com"
        :aria-invalid="customerEmail.length > 0 && !validEmail"
      />
      <p v-if="customerEmail && !validEmail" class="field-error">
        Enter a valid email address.
      </p>
    </div>

    <div class="form-field">
      <label for="customer-phone">Mobile number *</label>
      <input
  id="customer-phone"
  v-model="customerPhone"
  type="tel"
  inputmode="numeric"
  autocomplete="tel"
  maxlength="15"
  placeholder="Enter digits only"
  required
  @input="customerPhone = customerPhone.replace(/[^0-9]/g, '')"
  :aria-invalid="customerPhone.length > 0 && !validPhone"
/>
      <p v-if="customerPhone && !validPhone" class="field-error">
        Enter a phone number using digits only.
      </p>
    </div>
  </div>

  <div class="form-section booking-summary">
    <h3>Booking Summary</h3>

    <article
      v-for="item in cartItems"
      :key="item.id"
      class="summary-item"
    >
      <div>
        <strong>{{ item.topic }}</strong>
        <p>{{ item.teacher }} · {{ item.location }}</p>
        <p>Quantity: {{ item.quantity }}</p>
        <p>Price per lesson: AED {{ formatPrice(item.price) }}</p>
      </div>

      <strong>AED {{ formatPrice(item.subtotal) }}</strong>
    </article>

    <div class="summary-total">
      <span>Total amount</span>
      <strong>AED {{ formatPrice(cartTotal) }}</strong>
    </div>
  </div>

  <div class="form-section">
    <h3>Additional Information</h3>

    <div class="form-field">
      <label for="special-requirements">
        Special requirements or message (optional)
      </label>
      <textarea
        id="special-requirements"
        v-model="specialRequirements"
        rows="4"
        maxlength="500"
        placeholder="Enter any relevant learning requirements or additional information."
      ></textarea>

      <div class="character-count">
        {{ specialRequirements.length }}/500 characters
      </div>
    </div>
  </div>

<p v-if="errorMessage" class="error" role="alert">
  {{ errorMessage }}
</p>

 <button type="submit" :disabled="!validCheckout">
  Submit Booking
</button>

  <p class="required-note">* Required fields</p>
</form>
      </template>
    </section>

    <section v-else class="lessons-section">
      <div class="section-heading">
        <div>
          <h2>Available Lessons</h2>
          <p class="muted">
            Showing {{ sortedLessons.length }} of {{ lessons.length }} lessons
          </p>
        </div>
      </div>

      <div class="search-controls">
        <div class="control-group">
          <label for="lesson-search">Search lessons</label>
          <input
            id="lesson-search"
            v-model="searchQuery"
            type="search"
            placeholder="Search any lesson, location, price or spaces"
          />
        </div>

        <div class="control-group">
          <label for="teacher-filter">Filter by teacher</label>
          <select id="teacher-filter" v-model="selectedTeacher">
            <option value="all">All teachers</option>
            <option v-for="teacher in teachers" :key="teacher._id" :value="teacher._id">
              {{ teacher.firstName }} {{ teacher.lastName }}
            </option>
          </select>
        </div>

        <div class="control-group">
          <label for="sort-by">Sort by</label>
          <select id="sort-by" v-model="sortBy">
            <option value="topic">Subject</option>
            <option value="location">Location</option>
            <option value="price">Price</option>
            <option value="space">Spaces remaining</option>
          </select>
        </div>

        <div class="control-group">
          <label for="sort-direction">Direction</label>
          <select id="sort-direction" v-model="sortDirection">
            <option value="asc">Ascending</option>
            <option value="desc">Descending</option>
          </select>
        </div>

        <button
          type="button"
          class="reset-button"
          @click="searchQuery = ''; selectedTeacher = 'all'; sortBy = 'topic'; sortDirection = 'asc'"
        >
          Reset filters
        </button>
      </div>

      <p v-if="sortedLessons.length === 0" class="panel">
        No lessons match your search. Try another subject, location, teacher,
        price or number of remaining spaces.
      </p>

      <div v-else class="lesson-grid">
        <article
          v-for="lesson in sortedLessons"
          :key="lesson.id"
          class="lesson-card"
        >
          <div class="lesson-visual">
            <img
              v-if="getLessonImage(lesson.topic)"
              :src="getLessonImage(lesson.topic)"
              :alt="lesson.topic"
            />
            <span class="visual-label">LESSON</span>
            <span class="visual-title">{{ lesson.topic }}</span>
          </div>

          <h3>{{ lesson.topic }}</h3>
          <p><strong>Location:</strong> {{ lesson.location }}</p>
          <p><strong>Teacher:</strong> {{ lesson.teacher }}</p>
          <p><strong>Price:</strong> AED {{ formatPrice(lesson.price) }}</p>
          <p><strong>Spaces remaining:</strong> {{ lesson.space }}</p>

          <button
            type="button"
            :disabled="lesson.space <= 0"
            @click="addToCart(lesson)"
          >
            {{ lesson.space <= 0 ? 'Fully Booked' : 'Add to Cart' }}
          </button>
        </article>
      </div>
    </section>
  </main>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #f5f0e8;
  color: #342d27;
  font-family: "Segoe UI", Arial, Helvetica, sans-serif;
}

button,
input,
select,
textarea {
  font: inherit;
}

textarea {
  width: 100%;
  min-height: 110px;
  padding: 10px 12px;
  border: 1px solid #d8cbbd;
  border-radius: 7px;
  outline: none;
  background: #fffdf9;
  color: #342d27;
  resize: vertical;
}

textarea:focus {
  border-color: #94745a;
  box-shadow: 0 0 0 3px rgb(148 116 90 / 12%);
}

button {
  padding: 11px 18px;
  border: 1px solid #755b45;
  border-radius: 7px;
  background: #755b45;
  color: #fffaf3;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease, transform 0.2s ease;
}

button:disabled {
  background: #c9beb1;
  border-color: #c9beb1;
  color: #f8f4ee;
  cursor: not-allowed;
}

button:not(:disabled):hover {
  background: #5d4635;
  border-color: #5d4635;
  transform: translateY(-1px);
}

.app {
  width: min(1150px, 94%);
  margin: 0 auto;
  padding: 38px 0 50px;
}

/* Header */

.site-header,
.section-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

.site-header {
  margin-bottom: 38px;
  padding-bottom: 24px;
  border-bottom: 1px solid #ded3c5;
}

.site-header h1 {
  margin: 0 0 9px;
  color: #493729;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 2.2rem;
  letter-spacing: -0.7px;
}

.site-header p,
.lesson-card p,
.cart-item p {
  color: #786d61;
  line-height: 1.5;
}

/* Main panels */

.panel,
.lesson-card {
  padding: 23px;
  border: 1px solid #e5dbcf;
  border-radius: 12px;
  background: #fffdf9;
  box-shadow: 0 5px 18px rgb(73 55 41 / 5%);
}

.panel h2,
.section-heading h2 {
  color: #493729;
  font-family: Georgia, "Times New Roman", serif;
}

.lessons-section {
  margin-top: 24px;
}

.section-heading {
  flex-wrap: wrap;
  margin-bottom: 22px;
}

.section-heading h2,
.panel h2 {
  margin-top: 0;
}

.muted {
  color: #938577;
  font-size: 0.9rem;
}

/* Search and filters */

.search-controls {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
  align-items: end;
  gap: 15px;
  margin-bottom: 26px;
  padding: 20px;
  border: 1px solid #e5dbcf;
  border-radius: 11px;
  background: #eee6da;
}

.control-group {
  display: grid;
  gap: 8px;
}

.control-group label,
.checkout-form label {
  color: #514235;
  font-size: 0.92rem;
  font-weight: 600;
}

input,
select {
  width: 100%;
  min-height: 43px;
  padding: 10px 12px;
  border: 1px solid #d8cbbd;
  border-radius: 7px;
  outline: none;
  background: #fffdf9;
  color: #342d27;
}

input:focus,
select:focus {
  border-color: #94745a;
  box-shadow: 0 0 0 3px rgb(148 116 90 / 12%);
}

input::placeholder {
  color: #aa9d90;
}

.reset-button {
  min-height: 43px;
  background: #9b8977;
  border-color: #9b8977;
}

.reset-button:not(:disabled):hover {
  background: #796653;
  border-color: #796653;
}

/* Lesson cards */

.lesson-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(235px, 1fr));
  gap: 20px;
}

.lesson-card {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.lesson-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 9px 24px rgb(73 55 41 / 9%);
}

.lesson-card h3 {
  margin-top: 17px;
  color: #493729;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 1.2rem;
}

.lesson-card p {
  margin: 10px 0;
  overflow-wrap: anywhere;
}

/* Lesson visual */

.lesson-visual {
  display: flex;
  min-height: 125px;
  padding: 20px;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  gap: 10px;
  overflow-wrap: anywhere;
  border: 1px solid #e4d5c3;
  border-radius: 9px;
  background: linear-gradient(135deg, #e8d9c6, #d4bea4);
  color: #493729;
}

.visual-label {
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2.5px;
  color: #80654c;
}

.visual-title {
  font-family: Georgia, "Times New Roman", serif;
  font-size: 21px;
  font-weight: 700;
}

/* Lesson buttons */

.lesson-card button {
  width: 100%;
  margin-top: 13px;
}

/* Shopping cart */

.cart-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  padding: 19px 0;
  border-bottom: 1px solid #e9dfd3;
}

.cart-item h3 {
  margin-top: 0;
  color: #493729;
  font-family: Georgia, "Times New Roman", serif;
}

.remove-button {
  background: #a65d50;
  border-color: #a65d50;
}

.remove-button:not(:disabled):hover {
  background: #87463d;
  border-color: #87463d;
}

.total {
  color: #493729;
  text-align: right;
}

/* Checkout */

.checkout-form {
  display: grid;
  gap: 20px;
  max-width: 700px;
  margin-top: 30px;
}

.checkout-form h2 {
  margin-bottom: 7px;
}

.checkout-form button {
  margin-top: 10px;
}

/* Messages */

.notice {
  padding: 13px 16px;
  border-radius: 7px;
  overflow-wrap: anywhere;
}

.error,
.field-error {
  color: #98483f;
}

.error {
  border: 1px solid #e8c9c1;
  background: #f9e9e5;
}

.notice {
  border: 1px solid #e5d3b4;
  background: #f7eedc;
  color: #765b35;
}

/* Footer */

.site-footer {
  margin-top: 38px;
  padding: 18px 0;
  border-top: 1px solid #ded3c5;
  color: #8a7d70;
  font-size: 0.88rem;
  line-height: 1.6;
}

/* checkout form */

.form-intro {
  margin-top: -12px;
  color: #786d61;
  line-height: 1.6;
}

.form-section {
  display: grid;
  gap: 15px;
  padding: 20px;
  border: 1px solid #e5dbcf;
  border-radius: 10px;
  background: #fffdf9;
}

.form-section h3,
.confirmation-details h3 {
  margin: 0;
  color: #493729;
  font-family: Georgia, "Times New Roman", serif;
}

.form-row {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 15px;
}

.form-field {
  display: grid;
  gap: 8px;
}

.booking-summary {
  background: #f8f3eb;
}

.summary-item {
  display: flex;
  justify-content: space-between;
  gap: 15px;
  padding: 12px 0;
  border-bottom: 1px solid #e5dbcf;
}

.summary-item p {
  margin: 5px 0;
  color: #786d61;
  font-size: 0.9rem;
}

.summary-item > strong {
  white-space: nowrap;
}

.summary-total {
  display: flex;
  justify-content: space-between;
  gap: 15px;
  padding-top: 12px;
  color: #493729;
  font-size: 1.1rem;
}

.character-count {
  color: #938577;
  font-size: 0.8rem;
  text-align: right;
}

.field-error {
  margin: 0;
  font-size: 0.85rem;
}

.required-note {
  margin: -10px 0 0;
  color: #938577;
  font-size: 0.82rem;
}

.confirmation-details {
  margin: 20px 0;
  padding: 20px;
  border: 1px solid #e5dbcf;
  border-radius: 10px;
  background: #fffdf9;
}

.confirmation-details h3 {
  margin: 18px 0 10px;
}

.confirmation-details h3:first-child {
  margin-top: 0;
}

.confirmation-details p {
  line-height: 1.5;
  overflow-wrap: anywhere;
}

.checkout-form button {
  width: 100%;
}

@media (max-width: 650px) {
  .form-row {
    grid-template-columns: 1fr;
  }

  .summary-item {
    flex-direction: column;
  }

  .summary-total {
    font-size: 1rem;
  }
}

/* Mobile layout */

@media (max-width: 650px) {
  .app {
    padding-top: 25px;
  }

  .site-header,
  .section-heading,
  .cart-item {
    align-items: stretch;
    flex-direction: column;
  }

  .site-header h1 {
    font-size: 1.8rem;
  }

  .site-header button {
    width: 100%;
  }

  .total {
    text-align: left;
  }
}

.lesson-visual img {
  width: 100%;
  height: 125px;
  object-fit: cover;
  border-radius: 7px;
}

</style>