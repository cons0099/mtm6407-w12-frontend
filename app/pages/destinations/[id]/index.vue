<script setup>

import {SINGLE_DESTINATION_API_URL} from '../../../../utils';

const destination = ref({});

const route = useRoute();
const documentId = route.params.id;


const fetchDestination = async () => {
  const res = await fetch(SINGLE_DESTINATION_API_URL(documentId));
  try {
    if (res.ok) {
      const data = await res.json();
      destination.value = data.data;
    }
  } catch (err) {
    console.error('There was an error:', err);
  }
}


onMounted(() => {
  fetchDestination();
});

</script>

<template>
    <NuxtRouteAnnouncer />

    <div class="destinations-container">

        <img :src="destination?.image?.url" :alt="destination?.name" width="600" height="400" />

        <h2>{{ destination?.name }}</h2>

        <p>{{ destination?.description }}</p>
        
        <div class="have-visited">
            <h3>Have I visited?: </h3>
            <span v-if="destination?.haveVisited">&check;</span>
            <span v-else>&#10060;</span>
        </div>

        <div class="rating">
            <h3>Rating: ({{ destination?.rating }}) out of 10</h3>
        </div>

    </div>


</template>

<style scoped>

</style>