``` mermaid
flowchart TD
    START(Ninguém me ouve no MeshCore!)
    START --> VISADA{Você tem visada para algum repetidor que já faz parte da rede?}
    VISADA -->|sim| A{Você configurou um repetidor para fora de casa?}
    VISADA -->|não| SEMVISADA[Infelizmente a frequência usada pelos rádios LoRa só funciona se houver pouca ou nenhuma obstrução no caminho]
    A -->|sim| PREDEFBR{"Seu repetidor e companion estão usando a pre-definição Brasil (923.125 MHz/SF 8/BW 62.5)?"}
    A -->|não| INSTALLRPT
    PREDEFBR -->|não| USEPREDEFBR["Configure corretamente ambos dispositivos"]
    PREDEFBR -->|sim| B{"Seu repetidor identifica algum repetidor vizinho? (Gerenciamento remoto > Vizinhos > Descobrir Vizinhos)"}
    B -->|sim| C[Faça um traceroute até um repetidor vizinho]
    B -->|não| H
    C --> D{Algum SNR com valor negativo?}
    D -->|retorno| G[Seu repetidor está sofrendo interferência. Verifique a presença de switch converters nas proximidades, instale um filtro de ruído, ou instale a repetidora em outro local.]
    D -->|ida| F[O repetidor vizinho está sofrendo interferência, ou verifique sua potência de saída]
    D -->|ida e retorno, ou dá 'time out'| H[Conecte seu companion à antena do seu repetidor e tente pingar o repetidor vizinho]
    H --> I{Funcionou?}
    I -->|sim| K[O problema está no seu repetidor. Verifique se sua bateria está acima de 3.5V, troque o cabo IPEX ou a placa.]
    I -->|não| J[Troque a antena ou o cabo da antena]
    INSTALLRPT(Alvenaria e estruturas metálicas bloqueiam o sinal do LoRa. Instale uma repetidora para fora.)
```