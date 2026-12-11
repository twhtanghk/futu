<template>
  <v-container class='d-flex' style='height: 100%'>
    <v-row no-gutters style='height: 50vh'>
      <component
        v-for='i in codes'
        :is='$route.params.view'
        :initCode='i'
        @update:initCode='i = $event'
        :class='$vuetify.display.mdAndDown ? "col" : "col2"'
      />
    </v-row>
  </v-container>
</template>

<script lang='coffee'>
import ohlcChart from './ohlcChart'
import chart from './chart'
import option from './option'
import orderBook from './orderBook'
import {parse} from 'cookie'
api = require('../plugins/api').default

export default
  components:
    ohlcChart: ohlcChart
    chart: chart
    option: option
    orderBook: orderBook
  data: ->
    code: @$route.params.code
    name: null
    # array of [code, strikeDate, minPrice, maxPrice]
    codes: [
      ['800000', null, null, null]
      ['01211', null, null, null]
      ['00388', null, null, null]
      ['00700', null, null, null]
    ]
  beforeMount: ->
    if @routeMode
      @codes = @codeList()
      await @setTitle()
      return
    cookie = parse document.cookie
    if 'codes' of cookie
      @codes = JSON.parse cookie.codes
  computed:
    # /widget/ohlcChart/:market/:code shows a fixed comparison layout
    routeMode: ->
      @$route.params.view == 'ohlcChart' and @$route.params.code?
  methods:
    # [code, strikeDate, minPrice, maxPrice, freq, market]
    codeList: ->
      {market, code} = @$route.params
      [
        ['800000', null, null, null, '5', 'hk'] # 1: HSI
        [code, null, null, null, '1h', market] # 2: code 1 hour
        [code, null, null, null, '5', market] # 3: code 5 min
        [code, null, null, null, '1d', market] # 4: code 1 day
      ]
    setTitle: ->
      {market, code} = @$route.params
      @code = code
      @name = if market == 'hk'
        await api.getName {@market, @code}
      else
        @code
      document.title = "#{@code} #{@name}"
  watch:
    codes:
      handler: (newCodes, oldCodes) -> 
        return if @routeMode
        document.cookie = "codes=#{JSON.stringify newCodes}"
      deep: true
</script>

<style lang='scss' scoped>
.col2 {
  flex: 1 1 50%;
  height: 50%;
  width: 50%;
}

.col {
  flex: 1 1 100%;
  min-height: 300px;
  width: 100%;
}
</style>
