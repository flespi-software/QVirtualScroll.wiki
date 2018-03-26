In quasar.conf.js
```javascript
framework: {
  components: [
    'QWindowResizeObservable',
    'QInput',
    'QToggle',
    'QToolbar',
    'QToolbarTitle',
    'QDatetime',
    'QBtn',
    'QIcon',
    'QSearch',
    'QTooltip',
    'QModal',
    'QModalLayout',
    'QSlider',
    'QField',
    'QCheckbox'
  ]
}
```

In App.vue (You can use component without of Vuex modules):
```javascript
import {
    VirtualScrollList,
    channelsLogsModule,
    channelsMessagesModule,
    devicesMessagesModule
} from 'qvirtualscroll'
 
 components: {
   VirtualScrollList
 },
 beforeCreate () {
   this.$store.registerModule(MAIN_LOG_MODULE_NAME, channelsLogsModule(this.$store, Vue, LocalStorage, this.moduleName))
   this.$store.registerModule(MAIN_CHANNEL_MODULE_NAME, channelsMessagesModule(this.$store, Vue, LocalStorage, this.moduleName))
   this.$store.registerModule(MAIN_DEVICES_MODULE_NAME, devicesMessagesModule(this.$store, Vue, LocalStorage, this.moduleName))
 }
```
Examples of config view of component by type of module
```javascript
configByType: {
    'devicesMessages': {
       needShowFilter: true,
       needShowMode: true,
       needShowPageScroll: 'right left',
       needShowDate: true
     },
    'channelsLogs': {
       needShowFilter: true,
       needShowMode: true,
       needShowPageScroll: 'right left',
       needShowDate: true
    },
    'channelsMessages': {
       needShowFilter: true,
        needShowMode: true,
        needShowPageScroll: 'right',
        needShowDate: false
    }
}
```
Simple example of template:
````vue
<virtual-scroll-list
      v-if="type && active"
      :cols="cols"
      :items="messages"
      :actions="actions"
      :date="from"
      :mode="mode"
      :needShowMode="true"
      :needShowPageScroll="true"
      :needShowDate="true"
      :needShowFilter="true"
      :colsConfigurator="'toolbar'"
      :i18n="i18n"
      :filter="filter"
      :theme="theme"
      @change:filter="filterChangeHandler"
      @change:pagination-prev="paginationPrevChangeHandler"
      @change:pagination-next="paginationNextChangeHandler"
      @change:date="dateChangeHandler"
      @change:date-prev="datePrevChangeHandler"
      @change:date-next="dateNextChangeHandler"
      @action="actionsHandler"
      @change:mode="modeChange"
      @update:cols="updateColsHandler"
    >
</virtual-scroll-list>
````

You can use component with scoped slot:
````vue
<virtual-scroll-list
      v-if="type && active"
      :cols="cols"
      :items="messages"
      :actions="actions"
      :date="from"
      :mode="mode"
      :needShowMode="true"
      :needShowPageScroll="true"
      :needShowDate="true"
      :needShowFilter="true"
      :colsConfigurator="'toolbar'"
      :i18n="i18n"
      :filter="filter"
      :theme="theme"
      @change:filter="filterChangeHandler"
      @change:pagination-prev="paginationPrevChangeHandler"
      @change:pagination-next="paginationNextChangeHandler"
      @change:date="dateChangeHandler"
      @change:date-prev="datePrevChangeHandler"
      @change:date-next="dateNextChangeHandler"
      @action="actionsHandler"
      @change:mode="modeChange"
      @update:cols="updateColsHandler"
    >
      <list-item-custom slot="items" slot-scope="{item, index, actions, cols, etcVisible, actionsVisible, itemHeight, rowWidth}"
         :item="item"
         :index="index"
         :actions="actions"
         :cols="cols"
         :etcVisible="etcVisible"
         :actionsVisible="actionsVisible"
         @action="actionsHandler"
      />
    </virtual-scroll-list>
````
## Scoped slot
Component for scoped slot need design based on ListItem.vue. You can just expand yours component. All props is required. 
````vue
 <list-item-custom 
   slot="items" 
   slot-scope="{item, index, actions, cols, etcVisible, actionsVisible, itemHeight, rowWidth}"
   :item="item"
   :index="index"
   :actions="actions"
   :cols="cols"
   :etcVisible="etcVisible"
   :actionsVisible="actionsVisible"
   @action="actionsHandler"
 />

````