# Data Visualization
## Chapter 14: Big Data and Data Science — DAMA-DMBOK2

### Case Study: CovidTracker Pandemic Response Dataset
**Dataset:** CovidTracker Pandemic Response Dataset (3 years of daily COVID-19 data across 195 countries including case counts, hospitalizations, vaccinations, genomic sequencing, mobility data, and policy interventions for a national public health agency)
**Industry:** Public Health / Government
**Scenario:** CovidTracker is a national public health agency responsible for pandemic surveillance and response coordination across 50 states. They have 3 years of comprehensive pandemic data but struggle to communicate complex epidemiological trends to diverse audiences: elected officials (need simple summaries), public health directors (need actionable operational data), researchers (need detailed analytical views), and the general public (need accessible, trustworthy information). Misinformation thrives in the absence of clear, compelling visualizations. The agency's Chief Data Officer has tasked the analytics team with building a comprehensive data visualization and storytelling platform that serves all audiences while maintaining scientific rigor and public trust.

---

### Prompt 1: Visualization Strategy and Information Architecture

```
You are a DAMA-DMBOK2 data visualization strategist for public health. Design the visualization strategy and information architecture for CovidTracker's pandemic response dashboard platform.

Context:
- CovidTracker Pandemic Response Dataset: 195 countries, 50 states, 3,000+ counties, 3 years daily data
- Data domains: epidemiological (cases, deaths, hospitalizations), vaccination (doses, coverage, efficacy), genomic (variants, sequencing), mobility (movement patterns), policy (interventions, mandates)
- Audiences: elected officials (10), state health directors (50), county health officers (3,000), researchers (500), general public (millions)
- Platform: web-based (responsive), with embeddable widgets for media and government websites
- Design principles: clarity over decoration, accessibility (WCAG 2.1 AA), scientific accuracy, trust-building transparency

Deliverables:
1. Visualization strategy and principles:
   - Design philosophy:
     - Edward Tufte principles: maximize data-ink ratio, avoid chartjunk, show data variation not design variation
     - Accessibility-first: colorblind-safe palettes, screen reader compatibility, keyboard navigation
     - Trust-building: show data sources, methodology notes, uncertainty ranges, last updated timestamps
     - Progressive disclosure: summary → detail → raw data (each audience depth they need)
   - Audience-specific strategies:
     - Elected officials: 3-5 key metrics, trend arrows, simple charts, 1-page briefing
     - Health directors: operational dashboards, threshold alerts, resource planning views
     - Researchers: analytical tools, downloadable data, custom filtering, statistical summaries
     - Public: accessible language, context (vs last week, vs same time last year), myth-busting
   - Visual encoding standards:
     - Color: sequential (heat maps), diverging (above/below threshold), categorical (variant types)
     - Colorblind-safe palette: Viridis for sequential, RdBu for diverging, Set2 for categorical
     - Symbols: consistent iconography across all dashboards
     - Typography: clear hierarchy (title, subtitle, annotation, axis labels)
2. Information architecture:
   - Dashboard hierarchy:
     - Level 1 — National summary: 5 key metrics with sparklines, national map, trend summary
     - Level 2 — State/regional view: state comparison, regional hotspots, resource distribution
     - Level 3 — County detail: county-level data, facility-level where available
     - Level 4 — Analytical: custom date ranges, multi-variable exploration, statistical tools
   - Content organization:
     - Epidemiological section: cases, hospitalizations, deaths, testing
     - Vaccination section: coverage, equity, booster uptake, efficacy data
     - Variant section: genomic surveillance, variant proportions, emergence tracking
     - Mobility/behavior: movement patterns, compliance indicators
     - Policy: intervention timeline, effectiveness assessment
   - Navigation patterns:
     - Geographic drill-down: nation → state → county
     - Temporal exploration: last 7 days, 30 days, 90 days, custom range
     - Comparison: state vs state, county vs county, current vs previous wave
3. Chart type selection framework:
   - Temporal trends: line charts (multi-series for comparison), area charts (stacked for composition)
   - Geographic patterns: choropleth maps (rate per 100K), bubble maps (absolute counts), hex-tile maps (equal area representation)
   - Distributions: histograms (age distribution of cases), box plots (state-level variation)
   - Comparisons: bar charts (state rankings), slope charts (change over time), lollipop charts
   - Relationships: scatter plots (vaccination vs case rate), connected scatter (trajectory over time)
   - Proportions: waffle charts (vaccination coverage), stacked bars (variant proportions)
   - Part-of-whole: treemaps (hospitalization by age/condition), Sankey (patient flow)
4. Data storytelling framework:
   - Narrative structure for public communication:
     - Hook: "What's happening now?" (key metric, change direction)
     - Context: "How does this compare?" (vs last month, vs last year, vs other states)
     - Explanation: "Why?" (variant impact, policy changes, seasonal factors)
     - Action: "What should you do?" (recommended behaviors, resource availability)
   - Annotation strategy:
     - Policy events annotated on timeline charts (lockdown start, vaccine availability, mandate removal)
     - Threshold lines: hospital capacity, community transmission levels
     - Contextual callouts: explain unusual data points (reporting delays, data corrections)
   - Uncertainty communication:
     - Confidence intervals on projections
     - Data quality indicators (reporting completeness by state)
     - "Data as of" timestamps prominently displayed
     - Methodology notes accessible but not cluttering
5. Technical platform design:
   - Technology stack:
     - Visualization: D3.js (custom interactive charts), Observable (rapid prototyping)
     - Dashboard framework: React + Mapbox GL (maps) + Recharts (standard charts)
     - Data pipeline: Airflow → dbt → Snowflake → API → frontend
     - CMS: headless CMS for narrative content alongside data
   - Performance requirements:
     - Initial load: <3 seconds on broadband, <5 seconds on mobile
     - Interaction response: <200ms for filter/drill-down
     - Data freshness: hourly updates for key metrics, daily for detailed views
   - Accessibility:
     - WCAG 2.1 AA compliance for all visualizations
     - Alt text for all charts (auto-generated natural language summaries)
     - Data tables as alternatives to every chart
     - Keyboard navigation for all interactive elements

Include wireframes for each dashboard level, chart selection decision tree, color palette specification, and accessibility guidelines.
```

---

### Prompt 2: Interactive Dashboard Development

```
You are a DAMA-DMBOK2 data visualization developer for public health. Build the interactive dashboard system for CovidTracker.

Context:
- CovidTracker Pandemic Response Dataset: visualization strategy defined, now implementing
- Key dashboards to build: National Overview, State Comparison, County Deep-Dive, Vaccination Tracker, Variant Monitor
- Technical requirements: responsive (mobile-first), accessible, fast (CDN-delivered), embeddable
- Data pipeline: Snowflake → REST API (FastAPI) → React frontend with D3.js visualizations

Deliverables:
1. National overview dashboard:
   - Key metrics panel (top):
     - Daily new cases (7-day average), trend arrow, comparison to 2 weeks ago
     - Currently hospitalized, trend arrow, % of hospital capacity
     - Daily deaths (7-day average), trend arrow
     - Vaccination: % fully vaccinated, % boosted
     - Test positivity rate, trend arrow
   - National trend chart:
     - Multi-series line chart: cases, hospitalizations, deaths (normalized per 100K)
     - Interactive: hover for exact values, click to focus single series
     - Annotation layer: key events (variant emergence, policy changes, holidays)
     - Date range selector: preset ranges + custom date picker
   - Geographic view:
     - Choropleth map: case rate per 100K by state (color intensity)
     - Toggle: cases/hospitalizations/deaths/vaccination coverage
     - Hover: state name, current rate, trend direction
     - Click: drill down to state view
   - Community transmission levels:
     - Table/map showing CDC community levels (Low, Medium, High) by county
     - % of population in each level, trend over time
2. State comparison dashboard:
   - Ranking view:
     - Sortable table: all 50 states with key metrics
     - Spark charts inline: 30-day case trend per state
     - Color coding: above/below national average
     - Sort by: case rate, hospitalization rate, vaccination rate, test positivity
   - Multi-state comparison:
     - Select 2-5 states for side-by-side comparison
     - Synchronized timeline charts: same date range, same scale
     - Statistical comparison: significance testing between states
   - State trajectory plot:
     - Connected scatter: cases (x-axis) vs hospitalizations (y-axis) over time
     - Shows epidemic trajectory: growing → peaking → declining
     - Compare multiple states on same plot to show different pandemic phases
3. Vaccination tracker:
   - Coverage dashboard:
     - National progress: doses administered, fully vaccinated %, boosted %
     - Age group breakdown: bar chart of coverage by age group
     - Equity view: coverage by race/ethnicity, income level, rural/urban
     - Geographic: state-level vaccination map with county drill-down
   - Administration trends:
     - Daily doses administered (stacked by dose number: 1st, 2nd, booster)
     - Week-over-week change in administration rate
     - Supply vs demand: doses distributed vs administered
   - Efficacy and breakthrough:
     - Case rates: vaccinated vs unvaccinated (age-adjusted)
     - Hospitalization rates: vaccinated vs unvaccinated
     - Waning immunity indicators: breakthrough rates by time since last dose
4. Variant monitoring dashboard:
   - Variant proportions:
     - Stacked area chart: variant share over time (genomic surveillance data)
     - Emerging variant alert: new variants exceeding 1% threshold highlighted
     - Geographic spread: where is the new variant detected first and spreading?
   - Variant characteristics:
     - Comparison table: transmissibility, severity, immune evasion by variant
     - Growth rate: Rt (effective reproduction number) by variant
   - Genomic surveillance:
     - Sequencing coverage: % of cases sequenced by state (adequacy indicator)
     - Lineage tree: phylogenetic visualization of variant evolution
5. Embedded widgets and API:
   - Embeddable chart widgets:
     - Self-contained iframe widgets for news websites and government pages
     - Configurable: state/county, date range, metrics, size
     - Auto-updating: widgets pull latest data without page reload
   - Public data API:
     - RESTful API: /cases, /hospitalizations, /vaccinations, /variants
     - GraphQL for flexible queries
     - Rate limiting: 100 requests/minute for anonymous, 1000 for registered
     - Data download: CSV, JSON, Parquet exports
   - Social media optimized:
     - Auto-generated chart images for social sharing (OG tags)
     - Daily auto-posted graphics to agency social accounts
     - Shareable links with state preserved (bookmark any view)

Include React component architecture, D3.js chart implementations, API schema, and responsive design specifications.
```

---

### Prompt 3: Advanced Visualization Techniques

```
You are a DAMA-DMBOK2 advanced data visualization specialist. Implement advanced visualization techniques for CovidTracker's analytical and research audience.

Context:
- CovidTracker Pandemic Response Dataset: standard dashboards built, now building advanced analytical views for researchers and epidemiologists
- Advanced requirements: statistical visualizations, geospatial analysis, temporal animations, multi-variate exploration
- Tools: D3.js (custom), Observable notebooks (exploration), Kepler.gl (geospatial), Flourish (animated)

Deliverables:
1. Epidemiological curve (epicurve) visualization:
   - Advanced epicurve:
     - Stacked bar by case type: confirmed, probable, suspected
     - Overlay: 7-day moving average line
     - Log scale option: for exponential growth phase visualization
     - Rt overlay: effective reproduction number with confidence interval
     - Phase annotations: growth, peak, decline, plateau phases auto-detected
   - Nowcasting visualization:
     - Show reporting delay adjustment (gray area = expected but not yet reported)
     - Bayesian nowcasting estimate with uncertainty band
     - Compare naive count vs nowcast-adjusted count
2. Geospatial analysis visualizations:
   - Animated choropleth:
     - Time-lapse animation: watch the pandemic spread geographically over months
     - Playback controls: play, pause, speed, date slider
     - Color encoding: case rate intensity, with persistent legend
   - Hot-spot detection:
     - Statistical hot-spot analysis (Getis-Ord Gi*) visualized on map
     - Emerging hot-spots: areas showing significant increase (SaTScan cluster detection)
     - Hot-spot persistence: how long has each hot-spot been active?
   - Mobility flow maps:
     - Origin-destination flows: how people moved between counties
     - Correlation with case spread: mobility patterns predict future case spread
     - Intervention impact: mobility reduction during lockdown visualized
3. Multi-variate exploration:
   - Parallel coordinates plot:
     - Axes: case rate, vaccination rate, policy stringency, mobility change, test positivity, hospitalization rate
     - Each line = one state, colored by outcome (e.g., excess mortality)
     - Interactive brushing: select range on any axis to highlight matching states
   - Small multiples:
     - Grid of 50 mini-charts (one per state): same scale, same time range
     - Pattern recognition: quickly identify states with similar/different trajectories
     - Sortable by: current case rate, peak timing, decline rate
   - Scatter plot matrix:
     - All-pairs scatter plots for key variables
     - Interactive: click one plot to expand, brush to filter
     - Trend lines with confidence intervals
4. Uncertainty and model visualization:
   - Projection fan charts:
     - Median projection line + 50% and 90% confidence intervals (fan shape)
     - Multiple models: show projections from CDC ensemble + individual models
     - Actuals overlaid on previous projections (model accuracy visualization)
   - Scenario comparison:
     - "What if" scenarios visualized: no intervention vs current vs aggressive intervention
     - Ribbon charts showing range of outcomes under each scenario
   - Data quality visualization:
     - Completeness heat map: which states/metrics have reporting gaps
     - Reporting timeliness: days from event to report by state
     - Data correction magnitude: how much do numbers change after initial report
5. Storytelling and animated visualizations:
   - Scrollytelling narrative:
     - Long-form scrolling story combining text, charts, and animations
     - Example: "How the Delta variant changed the pandemic" — progressive reveal of data
     - Sticky charts that update as user scrolls through narrative sections
   - Animated race chart:
     - State ranking by cumulative cases/deaths, animated over time
     - Shows how relative position changed as pandemic hit different regions at different times
   - Connected scatter animation:
     - Hans Rosling-style: cases (x) vs deaths (y), bubble size = population, color = region
     - Animate over time: watch states move through pandemic phases
     - Trail: show trajectory path with fading trail

Include D3.js code for advanced charts, Observable notebook examples, animation specifications, and geospatial analysis methodology.
```

---

### Prompt 4: Accessibility and Inclusive Design

```
You are a DAMA-DMBOK2 accessible visualization specialist. Ensure CovidTracker's visualizations are fully accessible and inclusive for all users.

Context:
- CovidTracker Pandemic Response Dataset: dashboards serving millions of users including people with disabilities
- Accessibility requirements: WCAG 2.1 AA compliance (government mandate), Section 508
- User diversity: colorblind users (8% of male population), screen reader users, motor impairment users, cognitive accessibility needs
- Challenge: data visualizations are inherently visual — how to make them truly accessible?

Deliverables:
1. Color accessibility:
   - Colorblind-safe design:
     - Sequential palettes: Viridis, Inferno, Plasma (perceptually uniform, safe for all color vision types)
     - Diverging palettes: Blue-Orange (avoid red-green entirely)
     - Categorical: maximum 7 categories, distinct in both hue and luminance
     - Pattern overlay: optional pattern fills for print and severe color deficiency
   - High contrast mode:
     - Toggle for WCAG AAA contrast (7:1 ratio for text, 3:1 for graphical elements)
     - Dark mode with appropriate color adaptation
     - Ensure all data encodings work in grayscale
2. Screen reader accessibility:
   - Chart accessibility structure:
     - ARIA roles: img for decorative charts, figure + figcaption for informative
     - Alt text: auto-generated natural language summary of chart content
       - Example: "Line chart showing daily COVID-19 cases in the United States from January 2023 to December 2023. Cases peaked at 200,000 per day in January, declined to 30,000 by March, and remained between 20,000-50,000 for the rest of the year."
     - Data table alternative: every chart has a toggle to show as accessible data table
   - Sonification:
     - Convert chart data to audio for blind users
     - Pitch = value (higher pitch = higher number)
     - Tempo = time progression
     - Different instruments for different data series
3. Motor accessibility:
   - Keyboard navigation:
     - Tab to navigate between chart elements
     - Arrow keys to move between data points
     - Enter to select/drill-down
     - Escape to exit/go back
   - Touch targets:
     - Minimum 44×44px touch targets (mobile)
     - Adequate spacing between interactive elements
     - Long-press alternatives for hover interactions
4. Cognitive accessibility:
   - Plain language:
     - Toggle between technical and plain language descriptions
     - Jargon explained in tooltips (hover over "Rt" to see definition)
     - Reading level: 8th grade for public-facing content
   - Simplified views:
     - "Simple mode" toggle: removes secondary information, shows only key metrics
     - Progressive complexity: start simple, add detail on request
   - Information overload prevention:
     - Maximum 5-7 data points prominently displayed at once
     - Clear visual hierarchy: most important information largest/most prominent
     - Consistent layouts across pages (reduce cognitive load of learning new page)
5. Testing and compliance:
   - Automated testing: axe-core for WCAG compliance on every build
   - Screen reader testing: NVDA, JAWS, VoiceOver manual testing
   - User testing: include users with disabilities in testing panel
   - Compliance reporting: VPAT (Voluntary Product Accessibility Template) documentation

Include ARIA markup examples, alt text generation algorithms, keyboard navigation specifications, and VPAT template.
```

---

### Prompt 5: Data Visualization Operations and Governance

```
You are a DAMA-DMBOK2 visualization operations specialist. Establish the operational model for maintaining and governing CovidTracker's visualization platform.

Context:
- CovidTracker Pandemic Response Dataset: platform launched, serving millions of daily users
- Operational needs: daily data updates, chart maintenance, user support, performance monitoring, content governance
- Team: 3 visualization developers, 2 data engineers, 1 UX designer, 1 content editor
- Challenge: maintaining trust and accuracy while delivering timely updates during a fast-moving pandemic

Deliverables:
1. Data-to-visualization pipeline:
   - Daily data flow:
     - 8:00 AM: state reporting deadline (most states report by 8 AM ET)
     - 9:00 AM: automated data pipeline runs (ingest, validate, transform)
     - 9:30 AM: data quality checks pass/fail (automated)
     - 10:00 AM: dashboards auto-update if quality checks pass
     - 10:15 AM: automated social media posts with daily chart images
   - Data quality gates:
     - Completeness: minimum 45/50 states reporting
     - Plausibility: no single-day spike >200% without manual review
     - Consistency: no state reporting negative cases without correction note
     - If gate fails: dashboard shows "Data update delayed" message, data team investigates
2. Visualization quality assurance:
   - Pre-publish review checklist:
     - Data accuracy: spot-check 3 random values against source
     - Visual accuracy: chart correctly represents data (no axis tricks, no misleading scales)
     - Contextual accuracy: annotations and narratives are factually correct
     - Accessibility: passes automated accessibility scan
     - Performance: loads within 3 seconds on target devices
   - Correction policy:
     - Error detected: immediately display correction notice on affected chart
     - Historical corrections: annotate on timeline ("data revised for dates X-Y")
     - Transparent corrections: publish correction log accessible to all users
3. Trust and credibility framework:
   - Transparency measures:
     - Data sources clearly cited for every metric
     - Methodology documentation linked from every chart
     - Data limitations explicitly stated (e.g., "weekend reporting may be incomplete")
     - "About this data" section for each dashboard
   - Combating misinformation:
     - Permanent link to methodology for media reference
     - "Context" button on charts that might be misinterpreted
     - Proactive communication when data corrections or methodology changes occur
4. User engagement and feedback:
   - Usage analytics:
     - Dashboard views by page, by time, by geography
     - User flow: how do users navigate the site?
     - Engagement: time on page, interactions, return visits
   - Feedback mechanisms:
     - "Report an issue" button on every page
     - Monthly user satisfaction survey
     - Researcher advisory board: quarterly feedback on analytical tools
   - Content iteration:
     - A/B testing for new chart types and layouts
     - User testing: monthly usability tests with diverse participants
     - Iteration cycle: design → prototype → test → refine → deploy
5. Performance and scalability:
   - CDN delivery: static assets cached globally (CloudFront)
   - API caching: Redis cache for common queries (TTL aligned with data update schedule)
   - Load handling: prepare for viral moments (100x traffic spikes when major news breaks)
   - Monitoring: real-time latency, error rate, and availability dashboards
   - Incident response: visualization outage playbook

Include pipeline automation configurations, QA checklists, trust framework documentation, and scalability architecture.
```
