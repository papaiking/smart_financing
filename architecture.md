flowchart TB
%% ========== LAYER TITLES ==========
subgraph L1[Layer 1 – Channels & Ingestion]
direction LR
    subgraph L1C[Channels]
    direction TB
        CH_BRANCH[Branch / POS Scanners\n(PL/CC branches, SF dealer kiosks)]
        CH_DIGITAL[Customer Digital\nMobile app / Web portal\neKYC + selfie + upload]
        CH_EMAIL[Email Gateway\nBroker / partner submissions]
        CH_PARTNER_API[Partner API\nSF merchants push apps + invoices]
        CH_LOS_DROP[Existing LOS Drop Folder\nWatched folder / bucket]
    end

    subgraph L1I[Intake]
    direction TB
        INTAKE[Document Intake Service\n- Assign caseId\n- Compute hash\n- Store originals to DMS/ECM\n- Emit case.created event]
        DMS_ORIG[DMS / ECM\nImmutable originals\nEncrypted at rest]
    end
end

subgraph L2[Layer 2 – Orchestration & Workflow]
direction LR
    BUS[Event Bus\nKafka / RabbitMQ]
    WF[Workflow Engine\nCamunda / Temporal\nIntake → Classify → Extract → Validate → Fraud → Score → Decision → Disbursement]
    ROUTER[Product Router\nDispatch: PL / CC / SF\n(different checklists & rules)]
end

subgraph L3[Layer 3 – SIDP Core\n(Controlled Data Record Generator)]
direction TB
    SIDP[Samsung SIDP Engine\n(REST APIs)\n\nPre-process → OCR → Classify → Extract KV/Table\nLLM reasoning → Normalize → Confidence Scoring\nTemplate Management UI]
end

subgraph L4[Layer 4 – Validation & Business Rules]
direction LR
    VAL[Validation Services\n- Cross-document consistency\n- Income plausibility\n- Completeness checklist per product\n- Regulatory checks (SBV, privacy)]
    RULES[Business Rules Engine\nDrools / OPA\n- Eligibility (income, age, DTI, exposure)\n- Product & policy rules\n- KYC/AML: sanctions, PEP, blacklist]
end

subgraph L5[Layer 5 – Fraud Detection]
direction TB
    FRAUD_DOC[Document Forensics\nCopy-move, font/weight\nEXIF, re-print, stamp overlap]
    FRAUD_FACE[Face & ID Verification\nSelfie ↔ CCCD chip/photo\nLiveness + face match]
    FRAUD_DATA[Data-level Anomalies\nDuplicate apps, velocity\nBenford on income/amounts]
    FRAUD_GRAPH[Network / Graph Fraud\nNeo4j\nShared employer/address/device]
    FRAUD_ML[Fraud ML Model\nGradient-boosted\nFraud risk score + explanations]
end

subgraph L6[Layer 6 – Credit Intelligence & Decisioning]
direction TB
    FEAT[Feature Store\nIncome (declared vs observed)\nEMIs, balances, spend categories\nEmployment & residence stability]
    ENRICH[External Enrichment\nCIC, Telco score, Utilities\nInternal customer history]
    SCORECARDS[Scorecards\nPL scorecard\nCC scorecard (limit)\nSF scorecard (merchant + asset)]
    LOAN_REC[Loan Amount Recommendation\nDTI, disposable income, policy, collateral, fraud score\n→ Amount, Tenor, Interest tier + explanations]
    INSIGHTS[Loan Insights Service (LLM)\nApplicant summary\nAnomalies & cross-sell suggestions]
    DECISION[Decision Engine\nCombine scores + rules + fraud + HITL\n→ Auto-Approve / Auto-Decline / Refer-to-Underwriter]
end

subgraph L7[Layer 7 – Integration & Downstream]
direction LR
    LOS_UI[LOS / Underwriter UI\nPrefilled case, recommendation\nExplanation & flags]
    CORE_BANK[Core Banking\nLoan booking, account, disbursement]
    CARD_SYS[Card Management System\nCC issuance, limit setting]
    SF_PORTAL[SF Merchant Portal\nNear real-time decision\nto dealer/POS]
    DMS_FULL[DMS / ECM\nOriginals + Extracted JSON\nAudit trail + actions]
    DWH[Data Warehouse / Lakehouse\nMIS, monitoring, vintages\nModel retraining datasets]
    NOTIF[Notification Services\nSMS / Email / App push]
end

%% ========== CROSS-CUTTING ==========
subgraph SEC[Security & Compliance]
direction TB
    SEC1[TLS everywhere]
    SEC2[Encryption at rest\nField-level for PII]
    SEC3[RBAC, audit logs]
    SEC4[Data residency in VN\nTT 09/2020/TT-NHNN,\nNĐ 13/2023/NĐ-CP]
end

subgraph HITL[Human-in-the-loop Ops Console]
direction TB
    HITL_Q[Risk-based work queues\nby product/value]
    HITL_MC[Maker-Checker (4-eyes)]
    HITL_AL[Active learning feedback\ninto SIDP & models]
end

subgraph MLOPS[MLOps & Observability]
direction TB
    MLOPS_REG[Model registry,\nCI/CD, champion/challenger]
    MLOPS_DRIFT[Data & concept drift monitoring]
    MLOPS_METRICS[Logs, metrics, traces\nDashboards: STP, accuracy,\nHITL rate, fraud catch, TAT]
end

%% ========== FLOWS BETWEEN LAYERS ==========
%% L1 → L1I
CH_BRANCH --> INTAKE
CH_DIGITAL --> INTAKE
CH_EMAIL --> INTAKE
CH_PARTNER_API --> INTAKE
CH_LOS_DROP --> INTAKE

INTAKE --> DMS_ORIG
INTAKE --> BUS

%% L2 core
BUS --> WF
WF --> ROUTER
ROUTER --> SIDP

%% L3 → L4 & L5 & L6
SIDP --> VAL
SIDP --> FRAUD_DOC
SIDP --> FRAUD_DATA
SIDP --> FEAT

%% L4 flow
VAL --> RULES
RULES --> WF
RULES --> FEAT

%% L5 flow
FRAUD_DOC --> FRAUD_ML
FRAUD_FACE --> FRAUD_ML
FRAUD_DATA --> FRAUD_ML
FRAUD_GRAPH --> FRAUD_ML
FRAUD_ML --> DECISION
FRAUD_ML --> WF

%% L6 flow
FEAT --> SCORECARDS
ENRICH --> SCORECARDS
SCORECARDS --> DECISION
FEAT --> LOAN_REC
LOAN_REC --> DECISION
DECISION --> INSIGHTS
DECISION --> WF

%% L7 targets
DECISION --> LOS_UI
DECISION --> CORE_BANK
DECISION --> CARD_SYS
DECISION --> SF_PORTAL

SIDP --> DMS_FULL
WF --> DMS_FULL
DECISION --> DMS_FULL
FRAUD_ML --> DWH
SCORECARDS --> DWH
LOAN_REC --> DWH

DECISION --> NOTIF

%% Cross-cutting links (dashed)
classDef dashed stroke-dasharray: 5 5
SEC1 --- INTAKE
SEC2 --- DMS_ORIG
SEC3 --- WF
SEC4 --- DMS_FULL

HITL_Q --- LOS_UI
HITL_MC --- DECISION
HITL_AL --- SIDP

MLOPS_REG --- FRAUD_ML
MLOPS_REG --- SCORECARDS
MLOPS_DRIFT --- FEAT
MLOPS_METRICS --- WF
class SEC1,SEC2,SEC3,SEC4,HITL_Q,HITL_MC,HITL_AL,MLOPS_REG,MLOPS_DRIFT,MLOPS_METRICS dashed