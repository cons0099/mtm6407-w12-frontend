<script setup>

import { DESTINATIONS_API_URL } from '../../utils';

const destinations = ref([]);

const fetchDestinations = async () => {
  const res = await fetch(DESTINATIONS_API_URL);
  try {
    if (res.ok) {
      const data = await res.json();
      destinations.value = data.data;
    }
  } catch (err) {
    console.error('There was an error:', err);
  }
}


onMounted(() => {
  fetchDestinations();
});



</script>

<template>
  <div>
    <NuxtRouteAnnouncer />

    <ol class="destinations-list">
      <li v-for="destination in destinations" :key="destination.documentId">
        <NuxtLink :to="`/destinations/${destination.documentId}`">
          <img :src="destination.image.url" :alt="destination.name" width="500" height="300" />
          <h3>{{ destination.name }}</h3>
        </NuxtLink>
      </li>
    </ol>
   
  </div>
</template>

<style scoped>

.destinations-list {
  list-style: none;
  margin: 0;
  padding: 0;
}

</style>