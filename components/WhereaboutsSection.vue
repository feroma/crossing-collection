<template>
  <section id="whereabouts" class="whereabouts-section no-min-h">
    <div class="container">
      <div class="row align-items-center">


        <div class="col-sm-6 order-sm-2">
          <picture>
            <source
              :srcset="imageBaseUrl + '/italy_sm.jpg'"
              media="(max-width: 768px)"
            >
            <img
              :src="imageBaseUrl + '/italy.jpg'"
              alt="Map of Italy with the Crossing Collection destinations: Milan, Rome, Sicily and the Northern Sporades"
              class="fullimage"
              loading="lazy"
            >
          </picture>
        </div>
        <div class="col-sm-4 offset-sm-2 order-sm-1">
          <h2 class="section-title d-block text-center sans tbase text-uppercase">{{ data.title }}</h2>
          <h3 v-if="data.summary" class="summary serif" v-html="data.summary"></h3>
          <div class="body" v-html="data.body"></div>

        </div>
      </div>

    </div>
  </section>
</template>

<script>
export default {
  name: 'WhereaboutsSection',
  props: {
    data: {
      type: Object,
      required: true
    }
  },
  computed: {
    imageBaseUrl() {
      // definito in nuxt.config.js (env.imageBaseUrl)
      return process.env.imageBaseUrl
    }
  }
}
</script>
