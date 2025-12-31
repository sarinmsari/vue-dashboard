<style scoped>

</style>

<template>
<div class="card relative overflow-hidden flex flex-col items-center justify-center px-6 py-3 shadow-card bg-[#ffffff] h-fit w-full sm:w-[200px] rounded-[12px]">
    <div class="flex flex-col w-full items-start">
        <h4 class="font-[14px]">{{ cardData.title }}</h4>
        <div class="flex w-full justify-between items-end text-[28px]">
            <span class="font-[600]">{{ cardData.value }}</span>
            <span  :style="{'color': cardData.color_code}" class="text-[14px] flex">
                <span v-if="cardData.hasIcon" :style="{'background-color': cardData.color_code}" class="h-5 w-5 rounded-full mr-1"></span>
                <span v-else>{{ cardData.isUp?'^':'⌄' }} </span>
                {{ cardData.unit }}
            </span>
        </div>
    </div>
    <div :style="{'background-color': cardData.color_code}" class="w-full h-2 absolute bottom-0"></div>
</div>
</template>

<script setup>
    const props = defineProps({
        cardData: {
            type: Object,
            required: true
        }
    });

</script>