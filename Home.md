Welcome to the rx-hello wiki!

todo:

###  branch multiserv
* Get multiple services: weather, maps, city info, display onload
  appStream.onNext( type:'onload', data:{} )
  cloud.weather()
  cloud.geoPol()
  cloud.wthrGeoPol()

### branch refetch
* Provide UI to refetch data
* select a city in UI, refresh with new option

### branch anim
* start/stop weather animation : const rain = Rx.Observable

