<style>
.user_img {
  height: 500px;
  width: 100%;
}
</style>
<template>
  <div class="container mt-5">
    <div class="card">
      <img
        :src="this.user_detail.img"
        class="card-img-top user_img"
        alt="..."
      />

      <div class="card-body">
        <h5 class="card-title">Name : {{ this.user_detail.name }}</h5>
        <p class="card-text">Experience : {{ this.user_detail.experience }}</p>
        <p class="card-text">Designation : {{ this.user_detail.title }}</p>
      </div>
    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "Viewdetails",
  data() {
    return {
      card: "",
      user_detail: {}
    };
  },
  created() {
    this.card = this.$route.params.id;

    axios.get("http://localhost:5000/user").then(res => {
      const a = res.data.filter(
        element => String(element.id) === String(this.$route.params.id)
      );
      this.user_detail = a[0];
    });
  }
};
</script>
