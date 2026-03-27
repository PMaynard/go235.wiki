Simple Negative Acknowledgement (SNAK) is a proof of concept testing protocol to simulate traffic over a go235 session. SNAK sets expectations with an initial message, once the expectations are acknowledged it begins transmitting all data segments. Once they are all sent an Fin message is sent. At this point the receiver will preform an integrity check based on the expectation. If this fails it will request missing messages. SNAK operates in two modes: 

1. Producer - Sends data to a consumer. 
2. Consumer - Listens for data from a Producer. 

Figure 1 shows the SAK protocol. Any stage with a red mark has not been implemented in code. 

***Figure 1**: SNAK Sequence Diagram.*

```mermaid
sequenceDiagram
    autonumber
    
    loop Until All IDs Verified
        Producer->>+Consumer: Set Expectation 🔴
        Consumer->>+Producer: Ack Expectation 🔴
        
        loop Send Data
            Producer->>+Consumer: Send ID (1)
            Producer->>+Consumer: Send ID (2)
            Producer->>+Consumer: Send ID (n)
        end
        
        Producer->>+Consumer: Fin 
        
        Note over Consumer: Integrity Check
        
        alt Missing Data Detected
            Consumer-->>Producer: Request Reset/Resend All
            Note right of Producer: Process Restarts from Step 1
        else All Data OK
            Consumer->>Producer: Final ACK 🔴
            Note over Producer, Consumer: Terminate Loop
        end
    end
```

## Detailed Sequence Diagram 

This is an AI generated detailed diagram of SNAK based on the current implementation. 

***Figure 2**: Detailed Sequence Diagram.*
```mermaid
sequenceDiagram
    autonumber
    participant App as Go App Logic
    box "SNAK Protocol Layer" #f9f9f9
    participant SNAK as SNAK Engine (Go Struct)
    participant Enc as Encoder/Decoder
    end
    box "Transport Layer (OS/Network)" #e1f5fe
    participant UDP as net.UDPConn
    end
    participant Remote as Remote Peer

    Note over App, Remote: --- SENDING DATA ---
    
    App->>SNAK: SendObject(data)
    SNAK->>Enc: Marshal(data)
    Enc-->>SNAK: []byte (SNAK Packet)
    SNAK->>UDP: WriteToUDP(payload, addr)
    UDP->>Remote: 🌐 UDP Datagram
    
    Note over App, Remote: --- RECEIVING DATA ---
    
    Remote->>UDP: 🌐 UDP Datagram
    UDP-->>SNAK: ReadFromUDP()
    SNAK->>Enc: Unmarshal(buffer)
    
    alt 🟢 Valid SNAK Header
        Enc-->>SNAK: Parsed Object
        SNAK-->>App: OnMessage(parsedData)
    else 🔴 Malformed / Wrong Version
        Enc-->>SNAK: Error: Invalid Protocol
        SNAK-->>SNAK: Drop Packet / Log Error
        Note right of SNAK: (Skip to End)
    end
```
