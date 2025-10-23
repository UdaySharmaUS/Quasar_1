<template>

<q-page class="q-pa-md">

    <q-list 
    separator
    bordered>

        <q-item
            v-for="task in tasks"
            :key="task.id"
            v-ripple
            
            @click="task.completed = !task.completed"
            :class="!task.completed ? 'bg-orange-1' : 'bg-green'"
            clickable
            >
           
            <q-item-section side top>
                <q-checkbox v-model="task.completed"/>
            </q-item-section>

            <q-item-section >
                <q-item-label :class= "{'text-skrikethrough': task.completed}">
                    {{ task.name }}
                </q-item-label>
            </q-item-section>

        <q-item-section side top>
          <q-item-label caption>
            {{task.dueDate}}
        </q-item-label>
          <q-item-label caption>
            <small>{{task.dueTime}}</small>
        </q-item-label>
          <!-- <q-icon name="star" color="yellow" /> -->
        </q-item-section>
            
        </q-item>
    </q-list>
</q-page>
</template>

<script>
export default{
 data(){
    return{
        tasks:[
            {
                id: 1,
                name: 'Go to shop',
                completed: false,
                dueDate: '2019/05/12',
                dueTime: '18:30'
            },
            
            {
                id: 2,
                name: 'Get bananas',
                completed: false,
                  dueDate: '2019/05/12',
                dueTime: '18:30'
            },
            {
                id: 3,
                name: 'Get apples',
                completed: false,
                  dueDate: '2019/05/12',
                dueTime: '18:30'
            },

        ]
    }
 }
}
</script>

<style>

</style>