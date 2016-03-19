Welcome to the rx-hello wiki!

todo:

###  branch multiserv
* Get multiple services: weather, maps, city info
  appStream.onNext( type:'onload', data:{} )
  cloud.weather()
  cloud.geoPol()
  cloud.wthrGeoPol()

* Provide UI to refetch data
* start/stop weather animation : const rain = Rx.Observable
* select a city in UI, refresh with new option