<template>
  <q-layout view="hHh lpR fFf">
    <q-header elevated>
      <q-toolbar>

        <q-toolbar-title class="absolute-center">
          Quasar App
        </q-toolbar-title>
      </q-toolbar>
    </q-header>

    <q-footer>
       <q-tabs>
        <q-route-tab 
        v-for="nav in navs"
        :key="nav.title"
        :to="nav.to" 
        :icon="nav.icon" 
        :title="nav.title" />
      </q-tabs>
    </q-footer>

    <q-drawer
      v-model="leftDrawerOpen"
      show-if-above
      bordered
      :breakpoint="767"
      :width="250"
      content-class="bg-primary"
    >
      <q-list>
        <q-item-label header>Navigation</q-item-label>

        <q-item 
        v-for="nav in navs"
        :key="nav.title"
        :to="nav.to"
        exact
        clickable
        >
        <q-item-section avatar>
          <q-icon :name="nav.icon"></q-icon>
        </q-item-section>
        <q-item-section >
          <q-item-label>{{ nav.title }}</q-item-label>
        </q-item-section>

        </q-item>

       
      </q-list>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { ref } from 'vue'
// import EssentialLink from 'components/EssentialLink.vue'

const navs = [
  {
    title: 'ToDo',
    // caption: 'quasar.dev',
    icon: 'list',
    to: '/'
  },
  {
    title: 'Settings',
    // caption: 'github.com/quasarframework',
    icon: 'settings',
    to: "/settings"
  },
]

const leftDrawerOpen = ref(false)

function toggleLeftDrawer () {
  leftDrawerOpen.value = !leftDrawerOpen.value
}
</script>


<style>

@media screen and (min-width: 768px){
  .q-footer{
    display: none;
  }
}
</style>