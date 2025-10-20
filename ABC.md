graph TD
    subgraph "Nível 1: Core (Raiz)"
        Core[Switch Core/Raiz]
    end

    subgraph "Nível 2: Distribuição"
        DistA[Switch Distribuição A]
        DistB[Switch Distribuição B]
    end

    subgraph "Nível 3: Acesso (Cômodos)"
        Acesso1[Switch Acesso - Cômodo 1.0]
        Acesso2[Switch Acesso - Cômodo 2]
        Acesso3[Switch Acesso - Cômodo 3]
        Acesso4[Switch Acesso - Cômodo 4]
    end

    subgraph "Nível 4: Dispositivos Finais"
        subgraph "Cômodo 1: (Ex: Finanças)"
            PC1_1(Computador 1.1)
            PC1_2(Computador 1.2)
            Imp1(Impressora 1)
        end
        subgraph "Cômodo 2: (Ex: Marketing)"
            PC2_1(Computador 2.1)
            AP1(Ponto de Acesso Wi-Fi)
        end
        subgraph "Cômodo 3: (Ex: RH)"
            PC3_1(Computador 3.1)
            PC3_2(Computador 3.2)
        end
        subgraph "Cômodo 4: (Ex: Servidores Locais)"
            Serv1(Servidor 4.1)
            PC4_1(Computador 4.1)
        end
    end

    %% Conexões Hierárquicas
    Core --- DistA
    Core --- DistB

    DistA --- Acesso1
    DistA --- Acesso2

    DistB --- Acesso3
    DistB --- Acesso4

    Acesso1 --- PC1_1
    Acesso1 --- PC1_2
    Acesso1 --- Imp1

    Acesso2 --- PC2_1
    Acesso2 --- AP1

    Acesso3 --- PC3_1
    Acesso3 --- PC3_2

    Acesso4 --- Serv1
    Acesso4 --- PC4_1
