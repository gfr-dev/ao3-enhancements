<script setup lang="ts">
import type { SeriesFilter } from '#common'

const FiltersDataTable = useDataTable<SeriesFilter>()

const { filters } = useOption('hideSeries')
function renderData(filters: SeriesFilter[]) {
  return filters
    .map((filter, index) => [index, filter] as [number, SeriesFilter])
    .sort(([_ai, a], [_bi, b]) => a.name.localeCompare(b.name))
}

function removeFilter(filter: SeriesFilter) {
  filters.value.splice(filters.value.indexOf(filter), 1)
}
</script>

<template>
  <div mx="-4" relative mt-4>
    <div mx="sm:4" max-h-96 overflow-auto border rounded-md bg-default>
      <FiltersDataTable
        id="hideWorks-filters"
        :data="filters"
        :render-data="renderData"
        text="sm"
        w-full
        class="[&_td,&_th]:h-7 [&_td,&_th]:min-h-7 [&_td,&_th]:align-middle"
      >
        <template #header="{ inner }">
          <th scope="col" sticky top-0 z-10 bg-default text-muted-fg font-medium>
            <div flex="~ items-center justify-center " h-8 border-b>
              <Render :render="inner" />
            </div>
          </th>
        </template>
        <template #row="{ inner }">
          <tr
            bg="hover:muted/50"
            transition-colors
            class="[&:not(:last-child)]:border-b"
          >
            <Render :render="inner" />
          </tr>
        </template>
        <FiltersDataTable.Column accessor="invert">
          <template #cell="cell">
            <th w-1 scope="row">
              <Tooltip>
                <div flex="~ items-center justify-center" text="4" h-full w-min px-2>
                  <Icon v-if="cell.value" i-tabler-eye-exclamation op100 label="Show" />
                  <Icon v-else i-tabler-eye-off op40 label="Hide" />
                </div>
                <template #content>
                  <span v-if="cell.value">Always show works in this series - even if matched by other filters.</span>
                  <span v-else>Hide series.</span>
                </template>
              </Tooltip>
            </th>
          </template>
        </FiltersDataTable.Column>
        <FiltersDataTable.Column accessor="name">
          <template #cell="cell">
            <th scope="row">
              <div
                text="start"
                flex="~ items-center"
                ws-nowrap
              >
                <pre font="leading-[1em]" my-0.5 ws-pre-wrap>{{ cell.value }}</pre>
              </div>
            </th>
          </template>
          <template #header>
            <th colspan="2">
              Name
            </th>
          </template>
        </FiltersDataTable.Column>
        <FiltersDataTable.Column accessor="seriesId" header="ID">
          <template #cell="cell">
            <div text="xs tracking-tight center">
              <pre>{{ cell.value }}</pre>
            </div>
          </template>
        </FiltersDataTable.Column>
        <FiltersDataTable.Column id="actions">
          <template #cell="cell">
            <td w-2>
              <div mx-2 ws-nowrap>
                <button
                  class="input-ring"
                  text="4 muted-fg hover:default-fg"
                  cursor-pointer rounded-md
                  @click="removeFilter(cell.row.data)"
                >
                  <Icon i-codicon-trash label="Remove" />
                </button>
              </div>
            </td>
          </template>
        </FiltersDataTable.Column>
      </FiltersDataTable>
    </div>
  </div>
</template>
