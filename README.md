# 181591_sistemasERP

---
config:
  layout: elk
---
flowchart LR
    %% Left Side - CRM/SRM Foundation
    Activities([Activities])
    Customer([Customer])
    Lead([Lead])
    Supplier([Supplier])
    BPMaster([Business Partner Master])
    
    %% Service Track
    EquipCard([Equipment Card])
    ServiceCall([Service Call])
    ServiceContract([Service Contract])
    ServiceBilling([Service Billing])
    
    %% Sales Track
    Opportunity([Opportunity])
    Pricing([Pricing])
    SalesQuote([Sales Quotation])
    SalesOrder([Sales Order])
    DeliveryNote([Delivery Note])
    ARInvoice([AR Invoice])
    IncomingPayments([Incoming Payments])
    
    %% Purchasing Track
    PurchaseReq([Purchase Request])
    PurchaseQuote([Purchase Quotation])
    PurchaseOrder([Purchase Order])
    GoodsReceiptPO([Goods Receipt PO])
    APInvoice([AP Invoice])
    OutgoingPayments([Outgoing Payments])
    
    %% Inventory Track
    ItemMaster([Item Master])
    WarehouseMgmt([Warehouse Management])
    DemandPlanning([Demand Planning])
    BackorderReporting([Backorder Reporting])
    
    %% Production Track
    BOM([Bill of Materials])
    MRP([Material Requirements Planning])
    Sourcing([Sourcing])
    ProductionOrder([Production Order])
    IssueToProduction([Issue to Production])
    ReceiptFromProduction([Receipt from Production])
    ProductReporting([Product Reporting])
    
    %% Finance Track
    COA([Chart of Accounts])
    GLA([General Ledger Accounts])
    GLAD([G/L Account Determination])
    CostAccounting([Cost Accounting])
    InventoryAudit([Inventory Audit Report])
    JournalEntries([Journal Entries])
    FinancialPostings([Financial Postings])
    APARHub([AP / AR])
    CashMgmt([Cash Management])
    Reconciliation([Reconciliation])
    FinancialReporting([Financial Reporting])
    
    %% Reporting Track
    AccountBalances([Account Balances Report])
    
    %% CRM/SRM Connections
    Activities --> Customer
    Customer --> Lead
    Lead --> Supplier
    Supplier --> BPMaster
    Customer --> Opportunity
    
    %% Service Track
    Customer --> EquipCard
    EquipCard --> ServiceCall
    ServiceCall --> ServiceContract
    ServiceContract --> ServiceBilling
    ServiceBilling -.-> FinancialPostings
    
    %% Sales Track
    Opportunity --> Pricing
    Pricing --> SalesQuote
    SalesQuote --> SalesOrder
    SalesOrder --> DeliveryNote
    DeliveryNote --> ARInvoice
    ARInvoice --> IncomingPayments
    DeliveryNote --> FinancialPostings
    ARInvoice --> APARHub
    IncomingPayments -.-> APARHub
    
    %% Purchasing Track
    Supplier --> PurchaseReq
    PurchaseReq --> PurchaseQuote
    PurchaseQuote --> PurchaseOrder
    PurchaseOrder --> GoodsReceiptPO
    GoodsReceiptPO --> APInvoice
    APInvoice --> OutgoingPayments
    GoodsReceiptPO --> FinancialPostings
    APInvoice --> APARHub
    OutgoingPayments -.-> APARHub
    
    %% Inventory Connections
    Pricing --> ItemMaster
    EquipCard --> ItemMaster
    ItemMaster --> WarehouseMgmt
    WarehouseMgmt --> SalesOrder
    WarehouseMgmt --> PurchaseOrder
    WarehouseMgmt --> ProductionOrder
    DemandPlanning --> BackorderReporting
    DemandPlanning --> SalesOrder
    BOM -.-> DemandPlanning
    
    %% Production Track
    BOM --> MRP
    MRP --> Sourcing
    Sourcing --> ProductionOrder
    ProductionOrder --> IssueToProduction
    IssueToProduction --> ReceiptFromProduction
    ReceiptFromProduction --> ProductReporting
    IssueToProduction --> FinancialPostings
    ReceiptFromProduction --> ProductReporting
    
    %% Finance Main Path
    BOM --> COA
    COA --> GLA
    GLA --> GLAD
    GLAD --> CostAccounting
    CostAccounting --> InventoryAudit
    InventoryAudit --> JournalEntries
    JournalEntries --> FinancialPostings
    JournalEntries -.-> AccountBalances
    
    %% Finance AP/AR Path
    APARHub --> CashMgmt
    CashMgmt --> Reconciliation
    Reconciliation --> FinancialReporting
    
    %% Reporting Connections
    BackorderReporting --> AccountBalances
    AccountBalances --> ProductReporting
    
    %% Styling
    classDef crmSRM fill:#f0fdf4,stroke:#4ade80,stroke-width:2px
    classDef service fill:#fefce8,stroke:#facc15,stroke-width:2px
    classDef sales fill:#fff7ed,stroke:#fb923c,stroke-width:2px
    classDef purchasing fill:#ecfeff,stroke:#22d3ee,stroke-width:2px
    classDef production fill:#f5f3ff,stroke:#a78bfa,stroke-width:2px
    classDef inventory fill:#f5f5f5,stroke:#9ca3af,stroke-width:2px
    classDef finance fill:#fef2f2,stroke:#f87171,stroke-width:2px
    classDef reporting fill:#fdf4ff,stroke:#e879f9,stroke-width:2px
    classDef hub fill:#fff,stroke:#000,stroke-width:3px
    
    class Activities,Customer,Lead,Supplier,BPMaster crmSRM
    class EquipCard,ServiceCall,ServiceContract,ServiceBilling service
    class Opportunity,Pricing,SalesQuote,SalesOrder,DeliveryNote,ARInvoice,IncomingPayments sales
    class PurchaseReq,PurchaseQuote,PurchaseOrder,GoodsReceiptPO,APInvoice,OutgoingPayments purchasing
    class ProductionOrder,IssueToProduction,ReceiptFromProduction,ProductReporting,BOM,MRP,Sourcing production
    class ItemMaster,WarehouseMgmt,DemandPlanning,BackorderReporting inventory
    class COA,GLA,GLAD,CostAccounting,InventoryAudit,JournalEntries,FinancialPostings,APARHub,CashMgmt,Reconciliation,FinancialReporting finance
    class AccountBalances,ProductReporting reporting
