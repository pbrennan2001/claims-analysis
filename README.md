# Claims Analysis

This project takes insurance claim information and uses pandas and matplotlib to obtain and visualize billing patterns.

## Data Source

The data used for this project is based on a sample of claims for Stony Brook University Hospital from May 2024. This comes in the form of three distinct files: Header, Line, and Code. Header provides general information about the claims, while Line and Code give information about the Service Lines and Codes respectively.

### Details

#### 1. HEADER File (`STONYBRK_20240531_HEADER.csv`)
Contains one row per claim with high-level information:
- **ProspectiveClaimId**: Unique claim identifier
- **Provider NPIs**: Billing, Attending, Rendering, Referring, Operating providers
- **ServiceFromDate/ServiceToDate**: Service dates
- **PrimaryPayerName/PrimaryPayerCode**: Primary insurance payer
- **PlaceOfService**: Where services were rendered
- **WorkQueName**: Audit/review queue assignment

#### 2. LINE File (`STONYBRK_20240531_LINE.csv`)
Contains one row per service line (procedures/services):
- **ProspectiveClaimId**: Links to HEADER file
- **LinePos**: Line number on the claim
- **HCPCS**: CPT/HCPCS procedure code
- **Modifier1-4**: Procedure modifiers
- **DxMapDelim**: Shows which diagnosis codes justify this procedure
- **Charges**: Dollar amount billed for this line
- **Units**: Quantity of service

#### 3. CODE File (`STONYBRK_20240531_CODE.csv`)
Contains diagnosis codes (ICD-10):
- **ProspectiveClaimId**: Links to HEADER file
- **CodePos**: Position/order of diagnosis on claim
- **CodeValue**: ICD-10 diagnosis code
- **CodeQualifier**: Code type (ABF, ABK, etc.)

## How to Use

The layout of this project is based on having the three distinct files with proper headers. Once these are imported, each section is broken down into general exploration, relational data analysis, analysis using joins, and creative analysis. Relational analysis can be done whenever, but the merged files for the joined must be done in order to ensure data is available.

## Key Findings

* Medicare made up the highest claim count and the largest total charges, demonstrating its importance to the functioning of the hospital
* Acute Respiratory with Hypoxia (J96.01) Made up the largest number of claims, followed by Unspecified Hyperlipidemia (E78.5) and Essential Hypertension (I10)
* The most frequent CPT code used was 99291, which is used for general critical care, followed by 99233 which is used for general observation
* SB Internists had the highest number of total charges

## Required Libraries

* pandas>=1.3.0
* matplotlib>=3.4.0
