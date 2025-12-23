<template>
  <v-row>
    <v-col class="bg-purple v-col-6 v-col-sm-5">LOGO</v-col>
    <v-col class="bg-green hidden-xs">BOŞLUK</v-col>
    <v-col class="bg-grey v-col-6 v-col-sm-5">ADMIN</v-col>
  </v-row>


  <v-row class>
    <v-col class="v-col-12 bg-red">
      <v-row>
        <v-col class="bg-amber v-col-12">MENU-1</v-col>
        <v-col class="bg-purple v-col-12">MENU-2</v-col>
        <v-col class="bg-grey v-col-12">MENU-3</v-col>
        <v-col class="bg-grey v-col-4">8</v-col>
        <v-col class="bg-grey v-col-4">9</v-col>
        <v-col class="bg-grey v-col-4">10</v-col>

      </v-row>


    </v-col>
    <v-col class="v-col-9">
      <v-row>
        <v-col v-for="veri in veriler" class="v-col-6 v-col-sm-4 v-col-md-3 pa-1">
          <v-icon :icon="veri.icon"></v-icon>
          <p class="bg-blue">{{ veri.text }}</p>
        </v-col>
      </v-row>
    </v-col>
  </v-row>

</template>

<script setup>

var veriler = [
  {
    icon: 'mdi-account',
    text: "VERİ1"
  },
  {
    icon: 'mdi-account',
    text: "VERİ1"
  },
  {
    icon: 'mdi-account',
    text: "VERİ1"
  },
  {
    icon: 'mdi-account',
    text: "VERİ1"
  },
  {
    icon: 'mdi-account',
    text: "VERİ1"
  },
  {
    icon: 'mdi-account',
    text: "VERİ1"
  },
  {
    icon: 'mdi-account',
    text: "VERİ1"
  },
  {
    icon: 'mdi-account',
    text: "VERİ1"
  },
  {
    icon: 'mdi-account',
    text: "VERİ1"
  },
  {
    icon: 'mdi-account',
    text: "VERİ1"
  },
  {
    icon: 'mdi-account',
    text: "VERİ1"
  },
  {
    icon: 'mdi-account',
    text: "VERİ1"
  },
  {
    icon: 'mdi-account',
    text: "VERİ1"
  },
  {
    icon: 'mdi-account',
    text: "VERİ1"
  },
];

</script>

<style scoped>

</style>
