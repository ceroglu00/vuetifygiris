
<template>
  <v-text-field v-model="kullanıcı_giris.password"
                label="Password"
                :type="passwordOptions.gizli==true ? passwordOptions.hideType : passwordOptions.showType"
                :append-inner-icon="passwordOptions.gizli==true ? passwordOptions.hideIcon : passwordOptions.showIcon"
                @click:append-inner="ShowHidePassword"
  ></v-text-field>

</template>


<script setup>
import {reactive} from "vue";



var kullanıcı_giris = reactive(
  {
    id: "",
    password: "",
  }
)

var passwordOptions=reactive(
  {
    gizli:true,

    hideIcon:"mdi-eye-off",
    hideType:"password",

    showIcon:"mdi-eye",
    showType:null

  }
)

function ShowHidePassword(){
  passwordOptions.gizli = !passwordOptions.gizli

  setTimeout(()=>{
    passwordOptions.gizli=true;
  },500)

}


</script>


<style scoped>

</style>
