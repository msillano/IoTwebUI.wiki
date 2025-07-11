# Alternativa per device Zigbee

La serie di Zigbee e Thread adapter della ditta https://smlight.tech/ è molto vasta. Le caratteristiche dei vari modelli  sono comparate nella pagina iniziale.
L'obiettivo di tutti questi adapter è quello di gestire device Zigbee, tramite un broker MQTT.  L'UI a MQTT può essere la più varia, dal semplice ed immediato MQTT Explorer, a APP domotiche avanzate, oppure custom, con script.
  
Per fare alcune prove ho scelto il modello SLZB-06p7, vedi https://smlight.tech/manual/slzb-06/guide/slzb-models-overview/#slzb-06-models.
<img width="213" height="174" alt="Schermata 2025-07-11 alle 10 39 21" src="https://github.com/user-attachments/assets/812550be-a842-4641-a2b9-09787da5dc55" />


Il modello SLZB-06p7 può essere usato in due modi molto differenti (per dettagli vedi https://github.com/smlight-tech/slzb-os-zigbee-hub/tree/main ): 
- Zigbee Hub.
  PRO
     - si connette direttamente al broker MQTT.
  CONTRO
     - limite circa 10 device 
     - compatibile con solo un set limitato di device  
- Zigbee + Zigbee2mqtt 
  PRO
    - gestisce 300+ device Zigbee
  CONTRO
    - richiede Zigbee2mqtt (installazione complessa)