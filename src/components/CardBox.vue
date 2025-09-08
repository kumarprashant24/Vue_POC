<style>
.imageCard{
  height: 250px;
  width: 100%;
}
</style>
<template>
<div class="card">
  <img :src="card.img" class="card-img-top imageCard" alt="...">
  <div class="card-body">
    <h5 class="card-title">{{ card.title }}</h5>

    <router-link class="btn btn-primary" :to="`/viewdetails/${card.id}`">See Details</router-link>

  </div>
</div>
  </template>
  
  <script>
  export default {
    name: 'CardBox',
    props: {
      card:{}
    },
  }
  </script>
  