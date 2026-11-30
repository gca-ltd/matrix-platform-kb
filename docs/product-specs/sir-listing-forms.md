# SIR Listing Form Specifications — Reference Source

> Source: `raw/dash/BlankForm_*.docx` (6 form templates from SIR Anywhere.com / Sotheby's International Realty)
>
> **Role in Sharp Matrix**: These forms are the **canonical attribute catalog** for the MLS
> Draft (Qualification) checklist and later stages. Source workbook:
> `Check-list Listing Residential Properties and Land ENG 2026-2027.xlsx`.
> MLS stores live values in `seller_opportunities.x_checklist` and freezes them into
> `x_checklist_submitted` on Send to review. Mapped to RESO DD / `x_sm_*` keys in
> `matrix-mls` `src/lib/listingChecklist.ts`.
> See [property-field-mapping.md](../data-models/property-field-mapping.md) for the RESO ← SIR mapping.
>
> **Draft mandatory (30 Nov 2026):** a row blocks the Draft only when this workbook marks it with `*`.
> The Draft UI shows those starred Seller Details rows plus any row Read with AI or the broker has filled;
> empty optional groups stay hidden until something is recognised or added (search still finds the catalog).
> That is the five Seller Details rows below. "Contact person if Seller is a Company" is mandatory only
> when the seller is a company. The Draft shows this workbook, in its order, plus Identity and Listing type.
> Identity holds the Listing ID; Source of contact is the Seller Details row. Name of the broker is the header Listing broker, not a Draft row. The seller is typed in Name of the Seller, Telephone and E-mail; those values are not
> stored in MLS. A typed seller is matched to an existing contact (email, phone in any format, name in
> either order) and linked when the match is good. No match is a new contact, which the broker confirms
> before it is created in Sales Automation; preferred language is asked only in that confirmation.
> The Required column in later sections is the older form reading and does not, by itself, block the Draft.

## Residential Sale Listing

### Form Sections & Fields

#### Section 1: Seller Details
| Field | Required | Picklist Values |
|-------|----------|----------------|
| Name of the Seller (as per agreement) | Yes | — |
| Contact person if Seller is a Company | Yes, only when the seller is a company | — |
| Telephone | Yes | — |
| E-mail | Yes | — |
| Source of contact | Yes | Personal, Introducer, Company/CRM |
| Country of origin/residence | No | — |
| Preferred method of communication | No | — |
| Keyholder/Representative in CY | No | — |
| Telephone/email of keyholder | No | — |
| Keys in the office (yes/no) | No | YES / NO |

#### Section 2: Selling Details
| Field | Required | Picklist Values | Website Visible |
|-------|----------|----------------|-----------------|
| Price € | Yes | — | Yes |
| +VAT (yes/no) | Yes | YES / NO | Yes |
| VAT expiration date | No | — | No |
| Commissions % | Yes | — | No |
| Introducer fee | No | — | Not visible to seller |
| Exclusivity (yes/no) | Yes | YES / NO | Yes |
| Title deeds availability | Yes | YES / NO | Yes |
| Suitable for PR | Yes | YES / NO | Yes |
| Excluded from Marketing | No | YES / NO | No |
| Who else is selling | No | — | No |
| Where payments accepted | No | — | No |
| Seller's Banks of preference | No | — | No |
| Crypto payment possible | No | YES / NO | No |
| Check-list Data approved by Seller | Yes | YES / NO | No |

#### Section 3: Property Technical Details (Apartment)
| Field | Required | Picklist Values | Website Visible |
|-------|----------|----------------|-----------------|
| City, Area of location | Yes | — | Yes |
| Google maps point | Yes | — | Extended area |
| Address: str, № | Yes | — | No |
| Project name and unit number | No | — | No |
| Link to photos | Yes | — | Yes |
| Type of property | Yes | Apartment (standard), Duplex, Ground Floor, Penthouse, Studio, Whole Floor | Yes |
| Number of floors in building | Yes | Number | Yes |
| What floor | Yes | Number | Yes |
| № Bedrooms | Yes | Number | Yes |
| № Bathrooms | Yes | Number | Yes |
| № Guest WC | No | Number | Yes |
| Views | Yes | City, Garden, Mountain, Pool, Sea | Yes |
| Internal area (sq.m.) | Yes | Number | Yes |
| Covered Verandas (sq.m.) | Yes | Number | Yes |
| Covered area (calculated) | Auto | internal + covered verandas | Yes |
| Uncovered Verandas (sq.m.) | No | Number | Yes |
| Uncovered area (sq.m.) | No | Number | Yes |
| Roof garden (sq.m.) | No | Number | Yes |
| Garden area (sq.m.) | No | Number | Yes |
| Total area (sq.m.) | Auto | Sum of all areas | Yes |
| Elevator | Yes | YES / NO | Yes |
| Store room | Yes | YES / NO | Yes |
| Maid's room | No | YES / NO | Yes |
| Separate laundry room | No | YES / NO | Yes |
| Smart home | No | YES / NO | Yes |
| Swimming Pool | Yes | Private, Communal, None | Yes |
| Parking Covered Count | Yes | Number | Yes |
| Parking Uncovered Count | No | Number | Yes |
| Year of construction | Yes | — | Yes |
| Year of renovation | No | — | Yes |
| Furnishing | Yes | Furnished, Semi_furnished, Optionally_furnished, Unfurnished | Yes |
| Appliances/white goods | Yes | YES / NO | Yes |
| Air condition, VRV | Yes | YES / NO | Yes |
| Heating Type | Yes | Autonomous_heating_system, None | Yes |
| Heating Medium | Yes | underfloor_heating, fan_coil, electric_heating, gas, heat_pump, geothermal, lpg, fireplace, storage_heating, petrol, none | Yes |
| Amenities (complex) | No | — | Yes |
| Additional Extras | No | — | Yes |
| Distance to beach | No | — | Yes |
| Special notes | No | — | Yes |
| Property description (180 words) | Yes | — | Yes |

#### Section 4: Document Checklist

The workbook lists the same two paths on Apartment, House, Land and Multiple Apartments. The Draft keeps that structure and applies Cyprus checks that decide which extra documents each path needs (Department of Lands and Surveys, "Basic Information before the Purchase of Immovable Property"; Sale of Immovable Property (Specific Performance) Law 81(I)/2011). The workbook's one italic instruction — confirm the Title Deed reflects the property correctly and is in the name of the client; if it shows only land, request the Building Permit with approved plans and the Certificate of Final Approval — becomes an owner check and a property check on built forms.

**Apartment, House, Multiple Apartments — Title deeds available = yes**
- Seller is the registered owner. NO adds Authority to sell (power of attorney, company resolution or estate papers).
- Title Deed reflects the property correctly (not only land). NO adds Building Permit with approved plans, and Certificate of Final Approval (usually held by the seller's lawyer or the developer).
- Always: Title Deed, Plans.

**Apartment, House, Multiple Apartments — Title deeds available = no**
- Contract of Sale deposited at the Land Registry. NO is a note to the broker (the seller's lawyer should deposit it); it does not add a document.
- Contract of Sale with all attachments, Title Deed to the land on which the property is built, Building Permit with approved plans, Certificate of Final Approval, Plans.

**Land**
- Owner check only (no "reflects the property / only land" question; no Building Permit path from that check).
- With deed: Title Deed, Plans (+ Authority / bank letter when those answers require them).
- Without deed: Contract of Sale deposited question, Contract of Sale with all attachments, Plans (+ bank letter when mortgaged).

**Either path**
- Mortgage or loan on the property. YES adds a bank letter on the mortgage.

The Land Registry search certificate, the personal-prohibitions search and the energy performance certificate stay on the Review legal gate. They are not repeated here.

Saved answers from the older combined questions carry over: "says only land" YES is property check NO; "matches" YES is owner YES and property YES; "matches" NO is left unanswered so the broker answers the two checks separately.

**Read with AI (Artifacts → Document check list)**
- Every Artifacts file is classified (`title_deed`, `contract_of_sale`, `plans`, …, `supporting`, `media`).
- Matching files are linked onto the required Document check list rows (same storage path; no copy). Extra or supporting files land under **Additional documents** (`doc_type = supporting:<media_id>`).
- YES/NO answers (`title_deeds`, owner, reflects the property, mortgage, deposited contract) are filled as AI cells with evidence when the document shows those facts. A broker answer is never overwritten. The Legal reviewer still verifies every document in Review.
- **Link to photos** after Property Technical Details is one card: the workbook URL field plus photo/video upload and Google Drive import (Anyone with the link). Read with AI also imports Drive links from Artifacts.

#### Section 5: Listing Agreement
- Listing agreement signed (yes/no)

#### Section 6: Viewing Checklist
- Key holder, Contact person, Notice requirements

### House-Specific Differences
- No "Number of floors in building" / "What floor"
- Has "Plot area (sq.m.)" instead of "Garden area for ground-floor"

### Land-Specific Fields
| Field | Picklist Values |
|-------|----------------|
| Total land area (sq.m.) | Number |
| Land Type | Agricultural, Field, Plot, Plot within settlement |
| Town Planning Zone | Agricultural, Commercial, Industrial, Residential, Tourist, Other |
| Building Type | Commercial, Mixed-use, Office, Residential, Retail |
| Building density % | Number |
| Coverage % | Number |
| Floors allowed | Number |
| Height allowed (m) | Number |
| Electricity Type | Single_phase, Three_phase, Industrial |

### Multiple Apartments
Same as Apartment form but with columns for up to 4 units (B, C, D, E) sharing common seller details.

## Commercial Sale Listing (SIR Form)

### Property Subtypes & Styles

| Subtype | Styles |
|---------|--------|
| Hospitality | Bed & Breakfast, Hotel/Motel, Resort Business |
| Industrial | Flex Space, Manufacturing, R&D, Warehouse |
| Multi-Family | 2-4 Units, 5-20 Units, Over 20 Units |
| Office Building | General, Government, Medical, Condo |
| Retail | Restaurant, Auto/Vehicle, Daycare, Free Standing, Street Retail, General Use, Local Strip, Neighborhood Center, Regional Mall, SGL User (BigBox), Business |
| Other | Other Style |

### Commercial-Specific Fields
- Property Name, Building Area, Year Built
- Number of Floors, Zoning, Lot Size
- Parking Spaces (total, covered, uncovered)
- Net Operating Income, Capitalization Rate, Gross Income
- Operating Expense, Tax Amount, Tax Year

## Commercial Lease Listing (SIR Form)

Same property types as Commercial Sale, with lease-specific fields:
- Minimum Lease Rate, Maximum Lease Rate
- Date Available, Lease Type, Expires On

## Residential Rental Listing

Same property details as Residential Sale, with rental-specific fields:
- Monthly Rent, Date Available, Lease Term, Furnished status

## Person (Contact) Form

### SIR Contact Fields
- Title, First Name, Middle Name, Last Name, Suffix
- Company Name, Job Title
- Phone (Business, Mobile, Home, Fax)
- Email (Primary, Secondary)
- Address (Business, Home)
- Social Media (LinkedIn, Facebook, Twitter, Instagram, Other)
- Notes, Tags, Source

## Team Form

### SIR Team Fields
- Team Name, Team Description
- Team Leader (Person)
- Office Association
- Team Members list
- Team Phone, Team Email, Team Website
