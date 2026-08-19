# 181591_sistemasERP

```mermaid
---
config:
  layout: elk
---
flowchart LR

    %% =========================
    %% CRM / SRM
    %% =========================
    Activities([Activities])
    Customer([Customer])
    Lead([Lead])
    Supplier([Supplier])
    BPMaster([Business Partner Master])

    Activities --> Customer
    Customer --> Lead
    Lead --> Supplier
    Supplier --> BPMaster

    %% =========================
    %% SERVICE
    %% =========================
    EquipCard([Equipment Card])
    ServiceCall([Service Call])
    ServiceContract([Service Contract])
    ServiceBilling([Service Billing])

    Customer --> EquipCard
    EquipCard --> ServiceCall
    ServiceCall --> ServiceContract
    ServiceContract --> ServiceBilling

    %% =========================
    %% SALES
    %% =========================
    Opportunity([Opportunity])
    Pricing([Pricing])
    SalesQuote([Sales Quotation])
    SalesOrder([Sales Order])
    DeliveryNote([Delivery Note])
    ARInvoice([AR Invoice])
    IncomingPayments([Incoming Payments])

    Customer --> Opportunity
    Opportunity --> Pricing
    Pricing --> SalesQuote
    SalesQuote --> SalesOrder
    SalesOrder --> DeliveryNote
    DeliveryNote --> ARInvoice
    ARInvoice --> IncomingPayments

    %% =========================
    %% PURCHASING
    %% =========================
    PurchaseReq([Purchase Request])
    PurchaseQuote([Purchase Quotation])
    PurchaseOrder([Purchase Order])
    GoodsReceiptPO([Goods Receipt PO])
    APInvoice([AP Invoice])
    OutgoingPayments([Outgoing Payments])

    Supplier --> PurchaseReq
    PurchaseReq --> PurchaseQuote
    PurchaseQuote --> PurchaseOrder
    PurchaseOrder --> GoodsReceiptPO
    GoodsReceiptPO --> APInvoice
    APInvoice --> OutgoingPayments

    %% =========================
    %% INVENTORY
    %% =========================
    ItemMaster([Item Master])
    WarehouseMgmt([Warehouse Management])
    DemandPlanning([Demand Planning])
    BackorderReporting([Backorder Reporting])

    Pricing --> ItemMaster
    EquipCard --> ItemMaster
    ItemMaster --> WarehouseMgmt
    WarehouseMgmt --> SalesOrder
    WarehouseMgmt --> PurchaseOrder
    WarehouseMgmt --> ProductionOrder
    DemandPlanning --> BackorderReporting
    DemandPlanning --> SalesOrder

    %% =========================
    %% PRODUCTION
    %% =========================
    BOM([Bill of Materials])
    MRP([Material Requirements Planning])
    Sourcing([Sourcing])
    ProductionOrder([Production Order])
    IssueToProduction([Issue to Production])
    ReceiptFromProduction([Receipt from Production])
    ProductionReporting([Production Reporting])

    BOM --> MRP
    MRP --> Sourcing
    Sourcing --> ProductionOrder
    ProductionOrder --> IssueToProduction
    IssueToProduction --> ReceiptFromProduction
    ReceiptFromProduction --> ProductionReporting
    BOM -.-> DemandPlanning

    %% =========================
    %% FINANCE
    %% =========================
    COA([Chart of Accounts])
    GLA([General Ledger Accounts])
    GLAD([G/L Account Determination])
    CostAccounting([Cost Accounting])
    InventoryAudit([Inventory Audit Report])
    JournalEntries([Journal Entries])
    FinancialPostings([Financial Postings])

    COA --> GLA
    GLA --> GLAD
    GLAD --> CostAccounting
    CostAccounting --> InventoryAudit
    InventoryAudit --> JournalEntries
    JournalEntries --> FinancialPostings

    %% Operational postings
    ServiceBilling -.-> FinancialPostings
    DeliveryNote -.-> FinancialPostings
    GoodsReceiptPO -.-> FinancialPostings
    IssueToProduction -.-> FinancialPostings

    %% =========================
    %% AP / AR + CASH
    %% =========================
    APARHub([AP / AR])
    CashMgmt([Cash Management])
    Reconciliation([Reconciliation])
    FinancialReporting([Financial Reporting])

    ARInvoice --> APARHub
    IncomingPayments -.-> APARHub
    APInvoice --> APARHub
    OutgoingPayments -.-> APARHub

    APARHub --> CashMgmt
    CashMgmt --> Reconciliation
    Reconciliation --> FinancialReporting

    %% =========================
    %% REPORTING
    %% =========================
    AccountBalances([Account Balances Report])

    JournalEntries -.-> AccountBalances
    BackorderReporting --> AccountBalances
    AccountBalances --> ProductionReporting
    FinancialPostings --> FinancialReporting

    %% =========================
    %% STYLES
    %% =========================
    classDef crm fill:#f0fdf4,stroke:#22c55e,stroke-width:2px
    classDef service fill:#fefce8,stroke:#eab308,stroke-width:2px
    classDef sales fill:#fff7ed,stroke:#f97316,stroke-width:2px
    classDef purchasing fill:#ecfeff,stroke:#06b6d4,stroke-width:2px
    classDef inventory fill:#f5f5f5,stroke:#737373,stroke-width:2px
    classDef production fill:#f5f3ff,stroke:#8b5cf6,stroke-width:2px
    classDef finance fill:#fef2f2,stroke:#ef4444,stroke-width:2px
    classDef reporting fill:#fdf4ff,stroke:#d946ef,stroke-width:2px

    class Activities,Customer,Lead,Supplier,BPMaster crm
    class EquipCard,ServiceCall,ServiceContract,ServiceBilling service
    class Opportunity,Pricing,SalesQuote,SalesOrder,DeliveryNote,ARInvoice,IncomingPayments sales
    class PurchaseReq,PurchaseQuote,PurchaseOrder,GoodsReceiptPO,APInvoice,OutgoingPayments purchasing
    class ItemMaster,WarehouseMgmt,DemandPlanning,BackorderReporting inventory
    class BOM,MRP,Sourcing,ProductionOrder,IssueToProduction,ReceiptFromProduction,ProductionReporting production
    class COA,GLA,GLAD,CostAccounting,InventoryAudit,JournalEntries,FinancialPostings,APARHub,CashMgmt,Reconciliation,FinancialReporting finance
    class AccountBalances reporting
```
