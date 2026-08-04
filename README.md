
### SECTION A — Metadata (Fixed Identifiers)

* **1. country**
* **Definition:** The official name of the country.
* **LLM Instructions / Exceptions:** Extract directly from the document title or metadata; do not abbreviate.
* **Output Type:** Text


* **2. iso3**
* **Definition:** The standard 3-letter ISO code for the country.
* **LLM Instructions / Exceptions:** Map the country name to its ISO 3166-1 alpha-3 code.
* **Output Type:** Text


* **3. region**
* **Definition:** The geographic or institutional region classification (e.g., WHO/World Bank region).
* **LLM Instructions / Exceptions:** Assign based on standard World Bank regional groupings.
* **Output Type:** Text


* **4. income_group**
* **Definition:** The World Bank income classification category.
* **LLM Instructions / Exceptions:** Must be one of: Low, Lower-middle, Upper-middle, or High.
* **Output Type:** Text


* **5. policy_name**
* **Definition:** The official name of the national WASH policy, strategy, or legislative document.
* **LLM Instructions / Exceptions:** Extract the exact title as written on the cover page.
* **Output Type:** Text


* **6. publication_year**
* **Definition:** The year the policy document was officially published or adopted.
* **LLM Instructions / Exceptions:** Extract the 4-digit publication year. If multiple years exist, use the release/adoption year.
* **Output Type:** Integer


* **7. lead_ministry**
* **Definition:** The government ministry or agency primarily responsible for the policy.
* **LLM Instructions / Exceptions:** Identify the governing body (e.g., Ministry of Water, Ministry of Health).
* **Output Type:** Text


* **8. policy_duration_years**
* **Definition:** The total active span or target timeframe of the policy in years.
* **LLM Instructions / Exceptions:** Calculated as (End Year - Start Year). If open-ended, use target horizon year minus publication year.
* **Output Type:** Integer



---

### SECTION B — JMP Water Access (Quantitative Reference Data)

* **9. year**
* **Definition:** The reference year of the JMP dataset or survey.
* **LLM Instructions / Exceptions:** Fixed historical survey or reference year.
* **Output Type:** Integer


* **10. access_basic_national**
* **Definition:** Percentage of the total national population with at least basic water access.
* **LLM Instructions / Exceptions:** Expressed as a percentage out of 100.
* **Output Type:** Float (%)


* **11. access_basic_urban**
* **Definition:** Percentage of the urban population with at least basic water access.
* **LLM Instructions / Exceptions:** Expressed as a percentage out of 100.
* **Output Type:** Float (%)


* **12. access_basic_rural**
* **Definition:** Percentage of the rural population with at least basic water access.
* **LLM Instructions / Exceptions:** Expressed as a percentage out of 100.
* **Output Type:** Float (%)


* **13. access_limited_pct**
* **Definition:** Percentage of the population using limited water services (taking over 30 minutes round trip).
* **LLM Instructions / Exceptions:** Expressed as a percentage out of 100.
* **Output Type:** Float (%)


* **14. access_unimproved_pct**
* **Definition:** Percentage of the population using unimproved water sources.
* **LLM Instructions / Exceptions:** Expressed as a percentage out of 100.
* **Output Type:** Float (%)


* **15. access_surface_pct**
* **Definition:** Percentage of the population using surface water directly.
* **LLM Instructions / Exceptions:** Expressed as a percentage out of 100.
* **Output Type:** Float (%)


* **16. annual_rate_of_change**
* **Definition:** The yearly percentage point improvement rate in basic access.
* **LLM Instructions / Exceptions:** Historical or modeled annualized growth rate.
* **Output Type:** Float


* **17. urban_rural_gap**
* **Definition:** The percentage point difference between urban and rural basic water access.
* **LLM Instructions / Exceptions:** Computed as (Urban Basic % minus Rural Basic %).
* **Output Type:** Float (pp)


* **18. sdg_on_track**
* **Definition:** Binary indicator evaluating if current progress trajectories will achieve 100% access by 2030.
* **LLM Instructions / Exceptions:** Set to `1` if on track, `0` if off track.
* **Output Type:** Binary (0/1) [True/False equivalent]



---

### SECTION C — Wealth Quintile Inequality

* **19. q1_national**
* **Definition:** National basic water access percentage for the poorest wealth quintile (Q1).
* **LLM Instructions / Exceptions:** Direct extraction from JMP/DHS equity data.
* **Output Type:** Float (%)


* **20. q3_national**
* **Definition:** National basic water access percentage for the middle wealth quintile (Q3).
* **LLM Instructions / Exceptions:** Direct extraction from JMP/DHS equity data.
* **Output Type:** Float (%)


* **21. q5_national**
* **Definition:** National basic water access percentage for the richest wealth quintile (Q5).
* **LLM Instructions / Exceptions:** Direct extraction from JMP/DHS equity data.
* **Output Type:** Float (%)


* **22. q1_urban**
* **Definition:** Urban basic water access percentage for the poorest wealth quintile (Q1).
* **LLM Instructions / Exceptions:** Direct extraction from equity datasets.
* **Output Type:** Float (%)


* **23. q5_urban**
* **Definition:** Urban basic water access percentage for the richest wealth quintile (Q5).
* **LLM Instructions / Exceptions:** Direct extraction from equity datasets.
* **Output Type:** Float (%)


* **24. q1_rural**
* **Definition:** Rural basic water access percentage for the poorest wealth quintile (Q1).
* **LLM Instructions / Exceptions:** Direct extraction from equity datasets.
* **Output Type:** Float (%)


* **25. q5_rural**
* **Definition:** Rural basic water access percentage for the richest wealth quintile (Q5).
* **LLM Instructions / Exceptions:** Direct extraction from equity datasets.
* **Output Type:** Float (%)


* **26. inequality_gap_national**
* **Definition:** Absolute gap between the richest and poorest national wealth quintiles.
* **LLM Instructions / Exceptions:** Computed as (Q5 National % minus Q1 National %).
* **Output Type:** Float (pp)


* **27. inequality_gap_rural**
* **Definition:** Absolute gap between the richest and poorest rural wealth quintiles.
* **LLM Instructions / Exceptions:** Computed as (Rural Q5 % minus Rural Q1 %).
* **Output Type:** Float (pp)


* **28. inequality_gap_urban**
* **Definition:** Absolute gap between the richest and poorest urban wealth quintiles.
* **LLM Instructions / Exceptions:** Computed as (Urban Q5 % minus Urban Q1 %).
* **Output Type:** Float (pp)


* **29. gap_direction**
* **Definition:** Directional trend of the equity gap compared to previous survey periods.
* **LLM Instructions / Exceptions:** Categorical text value restricted to: `narrowing`, `widening`, or `stable`.
* **Output Type:** Text



---

### SECTION D — World Bank Macro Indicators

* **30. gdp_per_capita_usd**
* **Definition:** Gross Domestic Product per capita expressed in current US dollars.
* **LLM Instructions / Exceptions:** Reference World Bank annual national accounts data.
* **Output Type:** Float


* **31. health_exp_per_capita_usd**
* **Definition:** Current health expenditures per person in USD.
* **LLM Instructions / Exceptions:** Reference World Health Organization global health expenditure database.
* **Output Type:** Float


* **32. health_exp_pct_gdp**
* **Definition:** Total health expenditure expressed as a percentage of national GDP.
* **LLM Instructions / Exceptions:** Expressed as a percentage out of 100.
* **Output Type:** Float (%)


* **33. urbanization_rate_pct**
* **Definition:** Proportion of the national population residing in urban environments.
* **LLM Instructions / Exceptions:** Expressed as a percentage out of 100.
* **Output Type:** Float (%)


* **34. governance_score**
* **Definition:** Composite World Bank Worldwide Governance Indicator score.
* **LLM Instructions / Exceptions:** Standardized continuous scale ranging from -2.5 (weak) to +2.5 (strong).
* **Output Type:** Float



---

### SECTION E — Policy Objectives (LLM Extracted)

* *General Scoring Rubric for Sections E–K:* `0` = absent/not mentioned; `1` = briefly mentioned without context; `2` = mentioned with basic context; `3` = dedicated section or subsection exists; `4` = clear commitments with targets; `5` = central explicit commitment backed by measurable indicators and accountability mechanisms.
* **35. universal_access_commitment**
* **Definition:** Depth of policy commitment toward achieving 100% household water access.
* **LLM Instructions / Exceptions:** Score based on timeline targets and absolute scope coverage language.
* **Output Type:** Scale (0–5)


* **36. equity_focus_strength**
* **Definition:** Explicit policy focus on protecting or prioritizing poorest, vulnerable, or marginalized populations.
* **LLM Instructions / Exceptions:** Look for targeted pro-poor definitions and spatial equity framing.
* **Output Type:** Scale (0–5)


* **37. rural_targeting_strength**
* **Definition:** Specificity and operational depth of rural and remote area implementation mechanisms.
* **LLM Instructions / Exceptions:** Evaluate whether rural areas have designated investment chapters.
* **Output Type:** Scale (0–5)


* **38. gender_inclusion_strength**
* **Definition:** Explicit inclusion of women's representation, safety, and reduction of water collection burdens.
* **LLM Instructions / Exceptions:** Score higher if gender-disaggregated targets or MHM (Menstrual Hygiene Management) are addressed.
* **Output Type:** Scale (0–5)


* **39. climate_resilience_objective**
* **Definition:** Integration of drought-proofing, flood management, and climate-adaptive infrastructure planning.
* **LLM Instructions / Exceptions:** Look for explicit references to climate shocks, adaptation strategies, or green infrastructure.
* **Output Type:** Scale (0–5)


* **40. sustainability_objective**
* **Definition:** Focus on long-term operational and financial sustainability rather than initial asset construction alone.
* **LLM Instructions / Exceptions:** Assess asset management plans and post-construction support mechanisms.
* **Output Type:** Scale (0–5)


* **41. sdg6_alignment_strength**
* **Definition:** Direct alignment and citation of Sustainable Development Goal 6 targets and metrics.
* **LLM Instructions / Exceptions:** Check if the policy explicitly maps its objectives to SDG 6 indicators.
* **Output Type:** Scale (0–5)



---

### SECTION F — Water Resources Management

* **42. groundwater_management**
* **Definition:** Regulatory focus on groundwater extraction, aquifer recharge, and depletion prevention.
* **LLM Instructions / Exceptions:** Score based on permitting, abstraction controls, and monitoring rules.
* **Output Type:** Scale (0–5)


* **43. surface_water_management**
* **Definition:** Management strategies for rivers, lakes, and reservoirs intended for human supply.
* **LLM Instructions / Exceptions:** Look for allocation priorities and flow preservation measures.
* **Output Type:** Scale (0–5)


* **44. source_protection_strength**
* **Definition:** Legal enforcement of water source protection zones and contamination buffers.
* **LLM Instructions / Exceptions:** Check for buffer zone legislation around abstraction points.
* **Output Type:** Scale (0–5)


* **45. rainwater_harvesting**
* **Definition:** Promotion of rainwater collection systems as a formal supplementary supply source.
* **LLM Instructions / Exceptions:** Score higher if mandatory building codes or institutional subsidies exist.
* **Output Type:** Scale (0–5)


* **46. integrated_water_resource_mgmt**
* **Definition:** Multi-sector coordination across agriculture, industry, environment, and drinking water (IWRM).
* **LLM Instructions / Exceptions:** Look for river basin authorities or cross-sector allocation frameworks.
* **Output Type:** Scale (0–5)



---

### SECTION G — Infrastructure & Service Delivery

* **47. rural_water_supply_coverage**
* **Definition:** Comprehensiveness of rural piped networks and protected community scheme strategies.
* **LLM Instructions / Exceptions:** Focus on technical typologies and coverage scaling plans.
* **Output Type:** Scale (0–5)


* **48. household_connection_target**
* **Definition:** Ambition and quantitative targets for individual household tap connections.
* **LLM Instructions / Exceptions:** Distinguish between yard/premise taps versus shared public points.
* **Output Type:** Scale (0–5)


* **49. water_treatment_infrastructure**
* **Definition:** Formal planning for water treatment plants, purification, and centralized filtration.
* **LLM Instructions / Exceptions:** Evaluate mention of drinking water quality standards compliance.
* **Output Type:** Scale (0–5)


* **50. operation_maintenance_strategy**
* **Definition:** Structured framework for ongoing O&M, trained technical operators, and recurrent budgets.
* **LLM Instructions / Exceptions:** Look for specific maintenance protocols and spare-part supply chains.
* **Output Type:** Scale (0–5)


* **51. service_level_standard**
* **Definition:** Definition of minimum service parameters such as quantity, quality, and continuity (e.g., LPCD targets).
* **LLM Instructions / Exceptions:** Score higher if legal or regulatory service level benchmarks are specified.
* **Output Type:** Scale (0–5)



---

### SECTION H — Water Quality

* **52. water_quality_monitoring**
* **Definition:** Frequency and systematic coverage of routine water quality surveillance programs.
* **LLM Instructions / Exceptions:** Evaluate sampling protocols and regulatory compliance checks.
* **Output Type:** Scale (0–5)


* **53. water_safety_plan**
* **Definition:** Explicit adoption of risk-based Water Safety Plans (WSP) or equivalent safety frameworks.
* **LLM Instructions / Exceptions:** Check for institutionalized WSP implementation guidelines.
* **Output Type:** Scale (0–5)


* **54. water_testing_programme**
* **Definition:** Provisions for field test kits, accredited laboratory testing, and community-level tracking.
* **LLM Instructions / Exceptions:** Look for testing equipment allocation or laboratory capacity building.
* **Output Type:** Scale (0–5)


* **55. contamination_response**
* **Definition:** Established emergency protocols for responding to contamination events or outbreaks.
* **LLM Instructions / Exceptions:** Score higher if rapid containment, public notification, and remediation protocols exist.
* **Output Type:** Scale (0–5)



---

### SECTION I — Governance & Institutions

* **56. decentralised_governance**
* **Definition:** Devolution of administrative authority and accountability to local or district governments.
* **LLM Instructions / Exceptions:** Look for clear assignment of local government implementation mandates.
* **Output Type:** Scale (0–5)


* **57. community_participation**
* **Definition:** Institutionalization of community-level water committees and local ownership models.
* **LLM Instructions / Exceptions:** Evaluate community involvement in planning, operation, and management.
* **Output Type:** Scale (0–5)


* **58. institutional_coordination**
* **Definition:** Cross-ministry cooperation and inter-departmental working frameworks (e.g., Water, Health, Education).
* **LLM Instructions / Exceptions:** Check for joint steering committees or formal inter-agency compacts.
* **Output Type:** Scale (0–5)


* **59. public_private_partnership**
* **Definition:** Incorporation of Public-Private Partnerships (PPPs), private operators, or formal concessions.
* **LLM Instructions / Exceptions:** Look for explicit private sector integration pathways or regulatory frameworks.
* **Output Type:** Scale (0–5)


* **60. regulatory_framework**
* **Definition:** Independence and strength of utility regulation, tariff oversight, and service standard enforcement.
* **LLM Instructions / Exceptions:** Evaluate the presence of an autonomous regulatory body (e.g., a national water services regulatory board).
* **Output Type:** Scale (0–5)



---

### SECTION J — Finance

* **61. government_funding_commitment**
* **Definition:** Strength, predictability, and specificity of domestic public budget allocations.
* **LLM Instructions / Exceptions:** Look for explicit public funding commitments or capital expenditure lines.
* **Output Type:** Scale (0–5)


* **62. pro_poor_subsidy_strength**
* **Definition:** Mechanisms providing subsidized connections or social tariffs for low-income households.
* **LLM Instructions / Exceptions:** Check for targeted safety nets or lifeline tariff blocks.
* **Output Type:** Scale (0–5)


* **63. cost_recovery_mechanism**
* **Definition:** Policies governing tariff structures, willingness-to-pay principles, and revenue collection efficiency.
* **LLM Instructions / Exceptions:** Evaluate operational cost-recovery mandates for service providers.
* **Output Type:** Scale (0–5)


* **64. donor_aid_dependency**
* **Definition:** Relative reliance on external grants and donor funding relative to domestic resources.
* **LLM Instructions / Exceptions:** Note: Scored inversely or contextually; `5` indicates extreme structural dependence on external aid packages.
* **Output Type:** Scale (0–5)



---

### SECTION K — Monitoring, Digital Systems & Summaries

* **65. monitoring_framework_strength**
* **Definition:** Definition of Key Performance Indicators (KPIs), periodic reporting loops, and sector reviews.
* **LLM Instructions / Exceptions:** Check for institutionalized Joint Sector Reviews (JSRs) and monitoring guidelines.
* **Output Type:** Scale (0–5)


* **66. digital_monitoring_system**
* **Definition:** Integration of digital databases, IoT sensors, or real-time management dashboards (MIS).
* **LLM Instructions / Exceptions:** Look for modern web-based monitoring systems or automated data collection.
* **Output Type:** Scale (0–5)


* **67. community_water_committees**
* **Definition:** Specific operational presence and legal recognition of local water management boards/committees.
* **LLM Instructions / Exceptions:** Distinguish from general participation (Field 57) by focusing on formal administrative status.
* **Output Type:** Scale (0–5)


* **68. crisis_language_present**
* **Definition:** Presence of emergency, crisis, or acute vulnerability terminology regarding the water situation.
* **LLM Instructions / Exceptions:** Set to `1` if emergency/crisis frameworks are invoked, otherwise `0`.
* **Output Type:** Binary (0/1) [True/False equivalent]


* **69. investment_figure_cited**
* **Definition:** Explicit inclusion of a budgeted financial investment figure (in USD or local currency).
* **LLM Instructions / Exceptions:** Set to `1` if a specific budget envelope is declared, otherwise `0`.
* **Output Type:** Binary (0/1) [True/False equivalent]


* **70. coverage_trend_narrative**
* **Definition:** Concise single-sentence LLM summary describing the document's perspective on coverage trends.
* **LLM Instructions / Exceptions:** Strictly limited to a 1-sentence analytical summary.
* **Output Type:** Text


* **71. primary_barrier**
* **Definition:** The primary systemic barrier highlighted within the text hindering WASH progress.
* **LLM Instructions / Exceptions:** Categorized strictly as one of: `affordability`, `distance`, `infrastructure`, `contamination`, `seasonal`, `conflict`, or `quality`.
* **Output Type:** Text
