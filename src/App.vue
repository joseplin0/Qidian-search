<template>
  <div id="app">
    <!-- <img alt="Vue logo" src="./assets/logo.png"> -->
    <!-- <HelloWorld msg="Welcome to Your Vue.js App"/> -->
    <van-card
      v-for="item in bookList"
      :key="item.bid"
      num="2"
      price="2.00"
      desc="描述信息"
      :title="item.bName"
      :thumb="imageURL"
    />
  </div>
</template>

<script>
// import HelloWorld from "./components/HelloWorld.vue";
import axios from "axios";

export default {
  name: "app",
  components: {
    // HelloWorld
  },
  data() {
    return {
      imageURL:
        "https://img.yzcdn.cn/upload_files/2017/07/02/af5b9f44deaeb68000d7e4a711160c53.jpg",
      bookList: []
    };
  },
  methods: {
    getSanJianData() {
      axios
        .get(
          "https://m.qidian.com/majax/recommend/sanjiangList?pageNum=1&_csrfToken=PSSgMrYpnivHtpok3Ce2UXbSwpEnsvK6O1phk6na",
          {
            headers: {
              "Content-Type": "application/json"
            }
          }
        )
        .then(res => {
          if (res.data.code == 0) {
            this.bookList = res.data.data.records;
          }
        });
    }
  },
  created() {
    this.getSanJianData();
  }
};
</script>

<style>
#app {
  font-family: "Avenir", Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  /* text-align: center; */
  color: #2c3e50;
  margin-top: 60px;
}
</style>
