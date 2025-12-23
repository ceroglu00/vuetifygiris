<template>

  <p class="text-center bg-red">
    Hoşgeldiniz

    <v-icon size="15">mdi-account</v-icon>
  </p>


  <div class="pa-8">

    <v-text-field v-model="kullanıcı_giris.id" label="Username"></v-text-field>

    <PasswordButton :sifre="kullanıcı_giris.password"></PasswordButton>

    <!--    <v-icon icon="mdi-cog" color="red"></v-icon>-->
    <v-btn @click="Login" prepend-icon="mdi-login">Login</v-btn>


    <div class="my-12"></div>

    <v-text-field prepend-inner-icon="mdi-magnify" label="Search"></v-text-field>

  </div>

</template>

<script setup>

import {reactive} from "vue";
import PasswordButton from "@/components/PasswordButton.vue";

var kullanıcı_giris = reactive(
  {
    id: "",
    password: "",
  }
)

function Login() {
  // if (kullanıcı_giris.id == 'admin' && kullanıcı_giris.password == "123") {
  //   alert("GİRİŞ BAŞARILI")
  // } else {
  //   //YANLIŞ ID-ŞİFRE
  //   alert("YANLIŞ BİLGİLER")
  // }


  // TEK SATIRLI İF-ELSE
  // var sonuç = passwordOptions.gizli==true ? passwordOptions.hideType : passwordOptions.showType;


  //
  // if(passwordOptions.gizli){
  //   return passwordOptions.hideType
  // }else{
  //   return passwordOptions.showType;
  // }

}


</script>


<style scoped>


</style>
