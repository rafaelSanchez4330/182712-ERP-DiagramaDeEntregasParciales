# 182712-ERP-DiagramaDeEntregasParciales

```mermaid
flowchart TD
    A[Business Partner / Cliente] --> B[Sales Quotation<br/>Opcional]
    B --> C[Sales Order<br/>Pedido de cliente<br/>100 unidades]
    A --> C

    C --> D{¿Se entrega<br/>todo el pedido?}

    D -->|No, entrega parcial| E1[Delivery 1<br/>40 unidades]
    E1 --> F1[A/R Invoice 1<br/>40 unidades]
    F1 --> G1[Incoming Payment 1<br/>Pago parcial o total]

    E1 --> H1[Pedido sigue abierto<br/>Restan 60 unidades]
    H1 --> D

    D -->|No, segunda entrega parcial| E2[Delivery 2<br/>35 unidades]
    E2 --> F2[A/R Invoice 2<br/>35 unidades]
    F2 --> G2[Incoming Payment 2<br/>Pago parcial o total]

    E2 --> H2[Pedido sigue abierto<br/>Restan 25 unidades]
    H2 --> D

    D -->|Sí, última entrega| E3[Delivery 3<br/>25 unidades]
    E3 --> F3[A/R Invoice 3<br/>25 unidades]
    F3 --> G3[Incoming Payment 3<br/>Pago final]

    F1 --> Z[Pedido completado y cerrado]
    F2 --> Z
    F3 --> Z

```
