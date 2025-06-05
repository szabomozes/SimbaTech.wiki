







```plantuml

actor Játékos

usecase "Új játék indítás" as UC_0
usecase "Kilépés a játékból" as UC_1
usecase "Nehézség választás" as UC_2

Játékos -- UC_1
Játékos -- UC_2

UC_0 <.. UC_2 : "<<invokes>>"

usecase "Növény vásárlás" as UC_0_0
usecase "Állat vásárlás" as UC_0_1
usecase "Dzsip vásárlás" as UC_0_2
usecase "Tó építés" as UC_0_3
usecase "Út építés" as UC_0_4
usecase "Vadőr vásárlás" as UC_0_6
usecase "Pálya generálás" as UC_0_8
usecase "Játék sebesség állítás" as UC_0_9

Játékos -- UC_0_0
Játékos -- UC_0_1
Játékos -- UC_0_2
Játékos -- UC_0_3
Játékos -- UC_0_4
Játékos -- UC_0_6
Játékos -- UC_0_9

UC_0 ..> UC_0_0 : "<<precedes>>"
UC_0 ..> UC_0_1 : "<<precedes>>"
UC_0 ..> UC_0_2 : "<<precedes>>"
UC_0 ..> UC_0_3 : "<<precedes>>"
UC_0 ..> UC_0_4 : "<<precedes>>"
UC_0 ..> UC_0_6 : "<<precedes>>"
UC_0 ..> UC_0_8 : "<<invokes>>"
UC_0 ..> UC_0_9 : "<<precedes>>"
UC_0 ..> UC_1 : "<<precedes>>"

usecase "Állat elhelyezés" as UC_1_1
usecase "Növény elhelyezés" as UC_1_3
usecase "Vadőr elhelyezés" as UC_1_5
usecase "Vadőr irányítása" as UC_1_6
usecase "4 fő szállítás" as UC_1_7
usecase "Állat eladás" as UC_1_8

UC_0_1 <.. UC_1_1 : "<<extend>>"
UC_0_1 <.. UC_1_8 : "<<extend>>"
UC_0_2 ..> UC_1_7 : "<<include>>"
UC_0_0 <.. UC_1_3 : "<<extend>>"
UC_0_6 <.. UC_1_5 : "<<extend>>"
UC_0_6 <.. UC_1_6 : "<<extend>>"

usecase "Új pozíció" as UC_2_0
usecase "Állat lelövés" as UC_2_1
usecase "Orvvadász lelövés" as UC_2_2
UC_0_6 ..> UC_2_0 : "<<include>>"
UC_0_6 ..> UC_2_1 : "<<include>>"
UC_0_6 ..> UC_2_2 : "<<include>>"


```