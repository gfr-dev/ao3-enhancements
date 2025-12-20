<script setup lang="ts">
const { enabled } = useOption('hideWorks')
</script>

<template>
  <OptionRowCollapsable
    v-model:open="enabled"
    title="Work"
    subtitle="Hide individual works"
  >
    <OptionRowHideWorksTable />
  </OptionRowCollapsable>
</template>
