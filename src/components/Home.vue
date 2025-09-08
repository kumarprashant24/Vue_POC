<template>
    <div class="container mt-3">
      <div class="row gy-3">
        <div class="col-md-4"  v-for="card in cardDetails">
          <CardBox :card=card />
        </div>
      </div>
    </div>
  </template>
  
  <script>
  import CardBox from './CardBox.vue';
  import axios from 'axios'

  export default {
    name: 'Home',
    components:{
        CardBox
    },
    data(){
      return{
      cardDetails:[], 
      }
    },
    created(){
      axios.get("http://localhost:5000/user").then(res=>this.cardDetails = res.data)
    }
  }
  </script>
  