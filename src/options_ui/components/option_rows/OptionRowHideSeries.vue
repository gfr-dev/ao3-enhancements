<script setup lang="ts">
const { enabled } = useOption('hideSeries')
</script>

<template>
  <OptionRowCollapsable
    v-model:open="enabled"
    title="Series"
    subtitle="Hide works included in certain series"
  >
    <OptionRowHideSeriesTable />
  </OptionRowCollapsable>
</template>
