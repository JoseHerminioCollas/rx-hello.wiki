Welcome to the rx-hello wiki!

A repository to establish a base application architectures that utilize ReactJS and Reactive Extensions.

To the end of establishing this repository a demonstration application is created, goatstone.react-rx.Weather.
Weather displays information about the weather for a list of given cities.
[Image]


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

