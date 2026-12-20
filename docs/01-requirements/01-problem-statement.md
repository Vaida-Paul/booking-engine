# Business Requirements Document (BRD)

**Project Name:** Appointment & Resource Booking Engine  
**Document Version:** 1.1  
**Evidence review:** December 2026

## 1. Executive Summary

The Appointment & Resource Booking Engine is a proposed centralized digital scheduling platform designed to improve how healthcare providers and service-based businesses manage appointments, professional availability, and shared resources.

Appointment access and missed visits are documented challenges in outpatient healthcare. The [Association of American Medical Colleges (AAMC) and Vizient report](https://www.aamc.org/data-reports/report/ambulatory-access-measures-new-patient-median-lag-time) describes variations in the delay between scheduling and completing a new-patient visit. A [systematic review of appointment no-shows](https://pubmed.ncbi.nlm.nih.gov/29482948/) documents substantial missed-appointment rates across healthcare settings.

The proposed platform would act as a digital scheduling assistant, replacing fragmented phone-, paper-, and spreadsheet-based workflows where they are in use with a secure, real-time, role-based API. Patients would be able to book and manage appointments independently, professionals would manage schedules, and administrators would oversee clinic operations and resource allocation. These are **proposed system capabilities**, not claims about an existing deployed product.

## 2. Problem Statement & Market Context

Research identifies several scheduling and access challenges that this system is designed to address:

- **Excessive Wait Times:** An [AAMC/Vizient analysis of 53 participating organizations](https://www.aamc.org/media/59291/download) reported institution-level new-patient median scheduling-to-visit delays ranging from **5–26 days** in July 2019–February 2020 and **6–20 days** in January–June 2021. These are historical ranges across participating organizations, **not a current U.S. national median**. The report notes that excessive waits can harm patient experience and quality of care. The original **16.35-day national median** claim could not be independently substantiated.

- **High No-Show Rates:** A [2018 systematic literature review of 105 studies](https://pubmed.ncbi.nlm.nih.gov/29482948/) found an average no-show rate of approximately **23%** across the included international healthcare settings, with substantial regional variation. The review identified longer appointment lead times and prior no-show history as frequently reported determinants. No-shows waste capacity and can cause financial losses, but the often-repeated **$150 billion annual U.S. loss** figure lacks a transparent, independently verified calculation; see this [source audit](https://ainora.lt/blog/patient-no-show-cost-150-billion-study-2026). Accordingly, it is not treated here as an established fact.

- **Administrative Overhead:** Phone-based appointment coordination, cancellations, rescheduling, and manual availability checks create work for administrative teams. A [systematic review of appointment reminder systems](https://www.tandfonline.com/doi/pdf/10.2147/PPA.S93046) highlights the importance of supporting administrative processes for attendance, cancellation, rescheduling, and reallocating slots. **The original assertion that scheduling consumes 20% of staff workdays (1.5–2 hours) was not verified** and should be replaced with time-tracking data from a pilot clinic.

- **Double-Booking and Human Error:** Without an enforced, authoritative availability record, concurrent booking attempts can create scheduling conflicts. [PostgreSQL documentation on exclusion constraints](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-EXCLUSION) describes database-enforced rules that can prohibit conflicting records, providing a technical basis for overlap prevention. The prevalence of manual double-booking was **not quantified** by the sources reviewed.

## 3. Proposed Solution

The proposed solution is a scalable backend API that serves as the single source of truth for scheduling operations. The system supports three roles, each with tailored permissions:

1. **Patients:** Browse services, view real-time professional availability, and securely book or cancel appointments at any time without staff intervention.
2. **Professionals:** Sign in to view daily schedules, update appointment statuses (for example, Completed or No-Show), and manage their public profiles and hourly rates.
3. **Administrators:** Manage service types, onboard professionals, and oversee or modify appointments to handle emergencies and operational changes.

**Evidence-informed design consideration:** Automated appointment reminders are a potential complementary feature, not currently included in the core role capabilities above. A [BMJ Open systematic review and meta-analysis](https://bmjopen.bmj.com/content/6/10/e012116) found that text notifications reduced no-shows in the studied settings (15% versus 21%; risk ratio 0.75). This evidence **does not establish that self-service cancellation alone produces the same effect**.

## 4. Expected Business Impact & Success Metrics

The following figures are **proposed pilot targets**, not proven outcomes or industry-wide forecasts. Baselines should be measured before rollout, with outcomes reviewed after deployment.

- **Reduction in No-Show Rates:** **Target a 30–40% relative reduction** from the clinic's baseline no-show rate. Offer straightforward cancellations and make newly available slots visible to eligible patients. This target is aspirational; the [2018 no-show review](https://pubmed.ncbi.nlm.nih.gov/29482948/) establishes the scale of the problem, while [BMJ Open evidence](https://bmjopen.bmj.com/content/6/10/e012116) supports reminders as an additional intervention. Neither study validates a 30–40% reduction from this proposed platform alone. **KPI:** no-show appointments / eligible scheduled appointments, measured consistently before and after implementation.

- **Optimization of Administrative Time:** **Target a 50% reduction** in staff time spent on routine scheduling tasks, freeing capacity for patient-facing work. This is a business goal requiring pilot validation, not a published effect size. **KPI:** staff minutes spent on scheduling per 100 appointments, measured using consistent activity logs or time studies.

- **Prevention of Double-Booking:** **Target zero confirmed overlapping active appointments for the same constrained professional or resource.** Implement transactional booking and database-level conflict prevention. [PostgreSQL exclusion constraints](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-EXCLUSION) can enforce no-overlap rules for appropriately modeled time ranges. Pessimistic locking is another design option, but a blanket **100% elimination claim** is not justified without specifying all conflict rules and testing the implementation. **KPI:** confirmed conflicting bookings per 1,000 completed booking attempts; include concurrent-request tests.

- **Improved Resource Utilization:** Improve allocation of professional and room capacity using real-time availability and predefined service durations. **KPI:** booked resource-hours / available resource-hours, alongside appointment lead time and cancellation-slot refill rate. Improvement must be demonstrated against a measured baseline; no universal percentage is assumed.

## 5. Evidence and References

1. **AAMC & Vizient (2022).** _Ambulatory Access Measures: New Patient Median Lag Time._ [Report landing page](https://www.aamc.org/data-reports/report/ambulatory-access-measures-new-patient-median-lag-time) | [Full PDF](https://www.aamc.org/media/59291/download). Supports historical wait-time ranges and access concerns; does not substantiate a 16.35-day national median.
2. **Dantas et al. (2018).** _No-shows in appointment scheduling: a systematic literature review._ _Health Policy._ [PubMed](https://pubmed.ncbi.nlm.nih.gov/29482948/). Supports approximately 23% mean no-show rate across reviewed international studies and identified predictors.
3. **Robotham et al. (2016).** _Using digital notifications to improve attendance in clinic: systematic review and meta-analysis._ _BMJ Open._ [Full text](https://bmjopen.bmj.com/content/6/10/e012116). Supports the effect of text reminders on attendance and no-shows, not the impact of self-service booking alone.
4. **McLean et al. (2016).** _Appointment reminder systems are effective but not optimal._ _Patient Preference and Adherence._ [Article PDF](https://www.tandfonline.com/doi/pdf/10.2147/PPA.S93046). Discusses reminders and administrative support for cancellation, rescheduling, and slot reallocation.
5. **PostgreSQL Global Development Group.** _PostgreSQL Documentation: Exclusion Constraints._ [Official documentation](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-EXCLUSION). Technical basis for database-enforced non-overlap constraints.
6. **AInora (2026).** _Do No-Shows Really Cost US Healthcare $150 Billion a Year?_ [Source audit](https://ainora.lt/blog/patient-no-show-cost-150-billion-study-2026). Secondary investigation questioning the provenance and methodology of the widely repeated $150 billion estimate; not a primary cost study.

### Evidence limitations

- The original **16.35-day**, **20% staff-time**, and **$150 billion** claims were not sufficiently substantiated for unqualified use.
- The **30–40% no-show reduction** and **50% administrative-time reduction** are proposed targets requiring baseline measurement and evaluation.
- Preventing booking conflicts is a **technical acceptance criterion** dependent on correctly implemented rules, not a published business-impact statistic.
- Healthcare studies are useful context for this project but do not automatically generalize to every service-based business or geography.
