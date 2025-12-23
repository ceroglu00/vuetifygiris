<template>

  <p class="text-center bg-red">
    Hoşgeldiniz

    <v-icon size="15">mdi-account</v-icon>
  </p>


  <div class="pa-8">

    <v-text-field v-model="kullanıcı_giris.id"label="Username"></v-text-field>

    <v-text-field v-model="kullanıcı_giris.password"
                  label="Password"
                  :type="passwordOptions.gizli==true ? passwordOptions.hideType : passwordOptions.showType"
                  :append-inner-icon="passwordOptions.gizli==true ? passwordOptions.hideIcon : passwordOptions.showIcon"
                  @click:append-inner="passwordOptions.gizli = !passwordOptions.gizli;"

    ></v-text-field>

    <!--    <v-icon icon="mdi-cog" color="red"></v-icon>-->
    <v-btn @click="Login" prepend-icon="mdi-login">Login</v-btn>

    {{ kullanıcı_giris }}

    <div class="my-12"></div>

    <v-text-field prepend-inner-icon="mdi-magnify" label="Search"></v-text-field>

  </div>

</template>

<script setup>

import {reactive} from "vue";


var passwordOptions=reactive(
  {
    gizli:true,

    hideIcon:"mdi-eye-off",
    hideType:"password",

    showIcon:"mdi-eye",
    showType:null

  }
)

var kullanıcı_giris = reactive(
  {
    id: "",
    password: "",
  }
)

function Login() {
  if (kullanıcı_giris.id=='admin' && kullanıcı_giris.password=="123"){
    alert("GİRİŞ BAŞARILI")
  }else{
    //YANLIŞ ID-ŞİFRE
    alert("YANLIŞ BİLGİLER")
  }


  // TEK SATIRLI İF-ELSE
  // var sonuç = passwordOptions.gizli==true ? passwordOptions.hideType : passwordOptions.showType;


    //
    // if(passwordOptions.gizli){
    //   return passwordOptions.hideType
    // }else{
    //   return passwordOptions.showType;
    // }

}

function ShowHidePassword(){
    passwordOptions.gizli = !passwordOptions.gizli
    var isim = "ÇAĞRI"
}



</script>


<style scoped>


</style>
