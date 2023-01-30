```plantuml
@startuml

frame "VEHICLE" as VEHICLE #lightyellow{
    frame AUTOPILOT {
    rectangle ACU #lightgreen
    rectangle APBB #lightgreen
    }
rectangle "MISSION COMPUTER" as MISSIONCOMPUTER #lightgreen
}

frame "GROUND STATION" as GS #lightyellow{
rectangle "DCP SERVER" as DCPSERVER #lightblue
rectangle "GS CONTROLLER" as GSCONTROLLER #lightgreen
rectangle "CHARGER CONTROLLER" as CHARGERCONTROLLER #lightgreen
}


rectangle GCS #lightgreen

ACU<-down->APBB
GCS<-down->DCPSERVER
ACU<-down->MISSIONCOMPUTER
DCPSERVER<-right->ACU
DCPSERVER<-left->GSCONTROLLER
DCPSERVER<-down->CHARGERCONTROLLER

@enduml
```