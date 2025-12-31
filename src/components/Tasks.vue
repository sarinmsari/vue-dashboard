<style scoped>
.table_elem{
    padding: 10px 16px;
    text-align: start;
}
</style>

<template>
  <div class="w-full bg-white rounded-[12px] h-fit min-h-20 .shadow-card ">
    <div class="tasks-header flex w-full justify-between p-4">
      <button @click="()=>{}" class="bg-[#2563EB] text-white px-4 py-2 rounded-[8px] cursor-pointer">+ Add Task</button>
      <div class="search-section">
          <input type="text" @input="(e)=>handleSearch(e)" class="px-4 py-2 border-2 border-[#E5E7EB] rounded-[8px] focus:outline-none w-50 sm:w-[350px]" placeholder="Search..."/>
      </div>
    </div>

    <table class="w-full">
        <tr class="bg-[#F8FAFC]">
            <th class="table_elem">Task Name</th>
            <th class="table_elem">Status</th>
            <th class="table_elem">Assigned To</th>
            <th class="table_elem">Due Date</th>
            <th class="table_elem"></th>
        </tr>
        <template v-if="TasksToList.length">
            <tr v-if="TasksToList.length" v-for="(task,index) in TasksToList"
            :key="index"
            >
                <td class="table_elem">{{ task.task_name }}</td>
                <td class="table_elem">{{ task.status }}</td>
                <td class="table_elem">{{ task.assigned_to }}</td>
                <td class="table_elem">{{ task.due_date }}</td>
                <td class="table_elem hidden sm:block"><span class="cursor-pointer text-[16px]">...</span></td>
            </tr>
        </template>
        <tr v-else>
            <td colspan="5" class="table_elem text-center">
                No result found!
            </td>
        </tr>
    </table>
  </div>
</template>

<script setup>
    import {ref} from 'vue'
    import {taskStatus} from "@/enums/taskStatus"
    import _ from "lodash"

    let TaskDetails= [
        {
            task_name: "Design Homepage",
            status: taskStatus.in_progress,
            assigned_to: "John Doe",
            due_date: "May 15, 2024"
        },
        {
            task_name: "Update Server",
            status: taskStatus.completed,
            assigned_to: "Alice Smith",
            due_date: "May 10, 2024"
        },
        {
            task_name: "Client Meeting",
            status: taskStatus.pending,
            assigned_to: "Michael Brown",
            due_date: "May 18, 2024"
        },
        {
            task_name: "Write Report",
            status: taskStatus.in_progress,
            assigned_to: "Sarah Lee",
            due_date: "May 20, 2024"
        }
    ]

    let TasksToList = ref(TaskDetails);

    
    const handleSearch = _.debounce( (event) => {
        let searchQuery = event.target.value;
        if(!searchQuery.trim()){
            TasksToList.value = TaskDetails;
            return;
        }
        TasksToList.value = TaskDetails.filter((task)=>task.task_name.toLowerCase().includes(searchQuery));
        console.log(TasksToList.value);
    },300)
</script>
