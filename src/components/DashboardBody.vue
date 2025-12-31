<template>
  <div class="flex flex-col px-4 sm:px-10 w-full ">
    <!-- card section -->
    <div class="w-full sm:w-fit h-fit grid grid-cols-2 sm:grid-cols-4 gap-4">
      <Card
        v-for="(data, index) in cardData"
        :key="index"
        class="mt-10"
        :card_title="data.title"
        :card_value="data.value"
        :card_unit="data.unit"
        :isUp="data?.isUp"
        :color_code="data.color_code"
        :cardData="cardData[index]"
      />
    </div>

    <!-- graph section -->
     <Graph class="mt-10"/>

    <!-- tasks section -->
     <Tasks class="mt-10"/>
  </div>
</template>

<script setup>
import Card from "./Card.vue";
import Graph from "./Graph.vue";
import Tasks from "./Tasks.vue";

let cardData = [
  { title: "Total Sales", value: "$24,500", unit: "12%", isUp: true, color_code:"#22C55E" },
  { title: "New Users", value: "1230", unit: "8%", isUp: true, color_code:"#3B82F6" },
  { title: "Tickets", value: "78", unit: "open", hasIcon: true, color_code:"#F59E0B" },
  { title: "Bounce Rate", value: "$89", unit: "8%", isUp: true, color_code:"#EF4444" },
];
</script>
