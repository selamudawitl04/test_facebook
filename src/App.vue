<script setup>
import { ref } from 'vue'

// Hard-coded Facebook App ID
const fbAppId = '1801029507187308'

const user = ref(null)
const accessToken = ref(null)
const pages = ref([])
const instagramAccounts = ref([])
const errorMsg = ref(null)

// Load Facebook SDK
function loadFacebookSDK() {
  return new Promise((resolve) => {
    if (window.FB) return resolve(window.FB)
    window.fbAsyncInit = function () {
      FB.init({
        appId: fbAppId,
        cookie: true,
        xfbml: true,
        version: 'v19.0',
      })
      resolve(FB)
    }
    ;(function (d, s, id) {
      const fjs = d.getElementsByTagName(s)[0]
      if (d.getElementById(id)) return
      const js = d.createElement(s)
      js.id = id
      js.src = 'https://connect.facebook.net/en_US/sdk.js'
      fjs.parentNode.insertBefore(js, fjs)
    })(document, 'script', 'facebook-jssdk')
  })
}

// Login and fetch pages + Instagram accounts
async function facebookLogin() {
  const FB = await loadFacebookSDK()
  FB.login(
    async (response) => {
      if (response.authResponse) {
        accessToken.value = response.authResponse.accessToken

        try {
          // Fetch user profile
          const profileRes = await fetch(
            `https://graph.facebook.com/me?fields=id,name,email&access_token=${accessToken.value}`,
          )
          user.value = await profileRes.json()

          // Fetch Facebook Pages
          const pagesRes = await fetch(
            `https://graph.facebook.com/me/accounts?access_token=${accessToken.value}`,
          )
          const pagesData = await pagesRes.json()
          pages.value = pagesData.data

          // Fetch Instagram accounts linked to each page
          instagramAccounts.value = []
          for (const page of pages.value) {
            if (page.id) {
              const instaRes = await fetch(
                `https://graph.facebook.com/${page.id}?fields=instagram_business_account&access_token=${accessToken.value}`,
              )
              const instaData = await instaRes.json()
              if (instaData.instagram_business_account) {
                instagramAccounts.value.push({
                  pageId: page.id,
                  instagramId: instaData.instagram_business_account.id,
                  pageName: page.name,
                })
              }
            }
          }
        } catch (err) {
          errorMsg.value = err.message
        }
      } else {
        errorMsg.value = 'User cancelled login or did not fully authorize.'
      }
    },
    { scope: 'pages_show_list,instagram_basic' },
  )
}
</script>

<template>
  <div>
    <h2>Facebook / Instagram Access</h2>

    <button @click="facebookLogin">Login with Facebook</button>
    <p v-if="errorMsg" style="color: red">{{ errorMsg }}</p>

    <div v-if="user">
      <h3>Welcome, {{ user.name }}</h3>
      <h4>Facebook Pages:</h4>
      <ul>
        <li v-for="page in pages" :key="page.id">{{ page.name }} (ID: {{ page.id }})</li>
      </ul>

      <h4>Instagram Accounts:</h4>
      <ul>
        <li v-for="insta in instagramAccounts" :key="insta.instagramId">
          {{ insta.pageName }} → Instagram ID: {{ insta.instagramId }}
        </li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
button {
  background-color: #4267b2;
  color: white;
  padding: 8px 16px;
  border: none;
  cursor: pointer;
  font-weight: bold;
  border-radius: 4px;
}
button:hover {
  opacity: 0.9;
}
</style>
