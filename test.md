@startuml
actor Client
participant Server

Client -> Server : Send request
Server -> Server : Process request
Server --> Client : Send response
@enduml