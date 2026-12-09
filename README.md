# Novulis – Squat Assessment Engine (SAE)

### Evidence-Grounded AI for Squat Technique Assessment

**Designed and Developed by Aditi Moudgalya** for Hiring Assessment Submission for a Product Role at Novulis.

---

## 01. Project Ownership and Submission Scope

The Squat Assessment Engine (SAE) is an independently designed and developed AI-powered application, created by Aditi Moudgalya as part of her hiring assessment submission for a product role at Novulis.

This README file serves as comprehensive product documentation, incorporating a Product Requirements Document (PRD), architectural overview, implementation review, testing outcomes and product development decisions.

The public repository comprises:

- README – Product and technical documentation.
- SAE – 01 – Published Frontend.
- SAE – 02 – Product Demonstration.

The underlying implementation source files, assessment skill definitions and AI instructions are retained separately.

## 02. Product Access

| Resource | Access |
|---|---|
| Published Frontend | [Access Squat Assessment Engine](https://aditim-novulis-assessment.figma.site/) |
| Recorded Product Demonstration | Available separately in this repository |

**Application Availability:** The consumer-facing frontend is publicly hosted through Figma Make. The computational backend and n8n orchestration environment are hosted locally, with ngrok facilitating communication between the published frontend and locally hosted infrastructure.

Live video analysis requires the local services and ngrok tunnel to be operational. The recorded product demonstration provides an alternative means of reviewing the working end-to-end application.

---

**Product Requirements Document (PRD)** – Sections 03 through 08 collectively constitute the Product Requirements Document (PRD), encompassing product requirements, product experience, system architecture, technology selection, product and architectural decisions, and testing and validation.

---

## 03. Product Strategy, Requirements and Scope

### 3.1 Product Definition

| Attribute | Description |
|---|---|
| Product Name | Squat Assessment Engine (SAE) |
| Product Category | AI-Powered Fitness and Movement Assessment |
| Product Stage | Minimum Viable Product (MVP) |
| Primary Platform | Web Application |
| Primary Input | Side-view barbell squat recording |
| Primary Output | Interactive, evidence-grounded squat technique assessment |
| Assessment Reference | Supplied squat technique reference material |

### 3.2 Problem Statement

Individuals performing barbell squats may find it difficult to objectively assess their own technique using conventional video recordings.

While video recordings enable retrospective observation, interpreting movement mechanics, identifying potential technique deviations and translating these observations into actionable feedback requires considerable domain knowledge.

Furthermore, AI-generated movement assessments may introduce unsupported conclusions when the underlying visual or computational evidence is insufficient.

The product seeks to address these challenges by combining measurable movement evidence, reference-based assessment and explicit uncertainty within an accessible consumer-facing experience.

### 3.3 Target Users

The following indicative user segments informed the conceptual product design.

| User Segment | Primary Need |
|---|---|
| Beginner Strength Training Enthusiasts | Understand squat technique and identify areas requiring attention |
| Recreational Weightlifters | Review recorded movements and obtain structured technique feedback |
| Experienced Lifters | Inspect movement measurements and compare technique across repetitions |
| Fitness Coaches | Supplement observational assessment with structured computational evidence |

These represent proposed user segments rather than personas validated through primary user research.

### 3.4 Jobs to Be Done

**Functional Job**

When I record myself performing barbell squats, I want to understand how my movement compares with established technique guidance, so that I can identify areas requiring attention.

**Emotional Job**

I want to feel more informed and confident about interpreting my squat technique, without being misled by unsupported assessment conclusions.

### 3.5 Product Value Proposition

**Evidence-Grounded AI for Squat Technique Assessment.**

Transform conventional squat recordings into interactive, traceable and reference-based technique assessments that distinguish measurable observations from conclusions that cannot be reliably established.

### 3.6 Product Objectives

- Make computational movement analysis accessible through a consumer-facing application.
- Detect and analyse individual squat repetitions within uploaded recordings.
- Generate measurable evidence through anatomical and independent barbell tracking.
- Apply reference-based AI reasoning to the generated evidence.
- Provide transparent and actionable assessment findings.
- Explicitly communicate uncertainty and insufficient evidence.
- Enable users to independently inspect the evidence supporting assessment findings.

### 3.7 Product Design Principles

**Evidence Before Interpretation**

Assessment conclusions should be grounded in computational measurements and available visual evidence.

**Traceability by Design**

Users should be able to navigate from an assessment finding to its supporting evidence.

**Uncertainty Over Speculation**

The product should abstain from making technique judgements when the available evidence does not support a reliable conclusion.

**Reference Fidelity**

Assessment standards should originate from the supplied reference material rather than arbitrary AI-generated technique thresholds.

**Consumer Accessibility**

Technical complexity should be translated into an understandable and interactive product experience.

**Pre-emptiveness**

Foreseeable issues involving invalid inputs, unsupported conclusions, recording limitations and infrastructure failures should be addressed within the product experience wherever feasible.

### 3.8 Functional Requirements

The following table captures the functional requirements considered within the MVP.

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Accept user-uploaded squat recordings | Must Have |
| FR-02 | Validate supported file format, size and duration | Must Have |
| FR-03 | Provide source video preview and upload feedback | Must Have |
| FR-04 | Detect and track anatomical landmarks | Must Have |
| FR-05 | Identify individual squat repetitions and estimated bottom positions | Must Have |
| FR-06 | Derive quantitative movement measurements | Must Have |
| FR-07 | Independently track the visible barbell plate | Must Have |
| FR-08 | Generate playable annotated video | Must Have |
| FR-09 | Maintain an independently editable, reference-based assessment skill | Must Have |
| FR-10 | Generate structured, repetition-level and set-level AI findings | Must Have |
| FR-11 | Validate findings against assessment and evidence requirements | Must Have |
| FR-12 | Provide explicit uncertainty and Cannot Assess outcomes | Must Have |
| FR-13 | Display original and annotated recordings side by side | Must Have |
| FR-14 | Support evidence-linked video navigation | Must Have |
| FR-15 | Provide actionable technique feedback where supported | Must Have |
| FR-16 | Enable annotated video and structured report downloads | Should Have |
| FR-17 | Support playback speed adjustment and playback synchronisation | Should Have |
| FR-18 | Display granular, real-time processing status updates | Could Have |
| FR-19 | Generate consumer-friendly PDF and Excel reports | Could Have |

Prioritisation follows a simplified MoSCoW framework, reflecting the requirements and implementation scope of the current MVP.

### 3.9 Non-Functional Requirements

| Category | Requirement |
|---|---|
| Reliability | Handle invalid inputs and communicate processing failures |
| Explainability | Associate findings with supporting measurements, evidence and reference citations |
| Maintainability | Separate computational processing, assessment instructions, orchestration and presentation |
| Consistency | Use standardised assessment outcomes and structured data contracts |
| Usability | Present technical findings through an accessible consumer-facing interface |
| Responsible AI | Avoid unsupported conclusions and communicate uncertainty |
| Cost Efficiency | Minimise infrastructure requirements during MVP development |
| Privacy and Security | Limit demonstration usage to appropriate, non-sensitive recordings |

Production-grade security, scalability and availability requirements remain outside the implemented MVP scope.

### 3.10 MVP Success Criteria

The following criteria define functional success for the demonstration.

| Success Criterion | Evaluation Method |
|---|---|
| End-to-end processing | Upload a recording and receive an assessment through the consumer-facing application |
| Multi-repetition support | Detect and present individual candidate repetitions |
| Anatomical tracking | Generate frame-level anatomical landmark evidence |
| Independent barbell tracking | Generate a barbell trajectory independently of anatomical tracking |
| Visual evidence | Produce a playable annotated recording |
| Reference-based assessment | Generate findings associated with the supplied assessment reference |
| Assessment completeness | Return findings for all applicable configured criteria |
| Evidence traceability | Enable inspection of supporting frames, timestamps and measurements |
| Uncertainty handling | Return Cannot Assess when evidence is insufficient |
| Generalisation | Process additional recordings beyond the supplied baseline recording |
| Artefact delivery | Retrieve and download generated assessment outputs |

These are MVP functional success criteria and do not represent clinically or scientifically validated biomechanical accuracy targets.

### 3.11 MVP Scope

**In Scope**

- Single-camera, side-view barbell squat recordings.
- Two-dimensional anatomical landmark tracking.
- Independent barbell plate tracking.
- Repetition detection and movement measurements.
- Annotated video generation.
- Reference-based AI assessment.
- Structured assessment validation.
- Evidence-linked video playback.
- Downloadable annotated video and JSON assessment reports.
- End-to-end integration through a published consumer-facing application.

**Out of Scope**

- Production-grade cloud deployment.
- Granular backend-to-frontend processing status synchronisation.
- Real-time squat coaching during physical exercise.
- Multi-camera and three-dimensional biomechanical analysis.
- Medical assessment or injury diagnosis.
- User authentication and persistent user profiles.
- Historical assessments and longitudinal progress tracking.
- Consumer-facing PDF and Excel reports.
- Large-scale biomechanical accuracy validation.

---

## 04. Product Experience

### 4.1 Video Selection and Validation

The consumer-facing application accepts MP4 recordings, supports source video preview and validates inputs against supported file format, size and duration requirements.

### 4.2 Anatomical Landmark Tracking

Computer vision is used to identify and track anatomical landmarks, including the shoulders, hips, knees, ankles, heels and feet.

### 4.3 Repetition Detection and Movement Analysis

The computational engine identifies candidate squat repetitions, estimates movement phases and bottom positions, and derives quantitative measurements such as:

- Knee angle.
- Hip angle.
- Torso inclination.
- Relative hip and knee positioning.
- Descent and ascent duration.

### 4.4 Independent Barbell Tracking

The visible barbell plate is tracked independently of anatomical pose estimation, enabling analysis of its trajectory, horizontal displacement and alignment relative to an estimated midfoot reference.

### 4.5 Annotated Video Generation

The generated annotated recording incorporates:

| Annotation | Representation |
|---|---|
| Blue | Anatomical Landmark Tracking |
| Yellow | Barbell Plate Centre and Trajectory |
| Green | Estimated Midfoot Reference |

Frame-specific measurements and timestamps supplement the visual annotations.

### 4.6 Interactive Movement Comparison

Original and annotated recordings are presented side by side, with playback controls, playback synchronisation, adjustable playback speed and evidence-linked timestamp navigation.

### 4.7 Reference-Based AI Assessment

An independently maintained assessment skill derived from the supplied reference material covers 22 technique-related criteria across repetition-level and set-level observations.

Each finding is classified into one of three assessment outcomes:

- **Meets Standard**
- **Does Not Meet Standard**
- **Cannot Assess**

### 4.8 Structured Findings and Evidence Traceability

Assessment findings are accompanied by relevant supporting information, where available:

- Repetition identifier.
- Reference material citations.
- Evidence timestamps and frame references.
- Numerical measurements.
- AI-generated explanations.
- Actionable feedback.
- Uncertainty and evidence limitations.

### 4.9 Downloadable Outputs

Users can download the generated annotated video and structured JSON assessment report for subsequent review.

### 4.10 End-to-End User Journey

1. Select and upload a squat recording.
2. Preview the source video.
3. Initiate squat assessment.
4. Receive the generated assessment.
5. Review movement measurements and technique findings.
6. Compare original and annotated recordings.
7. Navigate to supporting evidence.
8. Review actionable feedback and assessment limitations.
9. Download generated assessment artefacts.

---

## 05. System Architecture

The application follows a modular architecture that separates the consumer experience, workflow orchestration, deterministic computational processing and AI-based assessment.

```mermaid
flowchart TD
    A["Consumer-Facing Application - Figma Make"] <--> B["HTTPS Tunnel - ngrok"]
    B <--> C["Locally Hosted n8n - Docker"]
    C <--> D["Locally Hosted Python Backend"]
    D --> E["Computer Vision Processing"]
    E --> F["Movement and Repetition Analysis"]
    E --> G["Independent Barbell Tracking"]
    F --> H["Video Annotation and Evidence Generation"]
    G --> H
    H --> I["Assessment Request Preparation"]
    J["Reference-Based Assessment Skill"] --> I
    I --> C
    C <--> K["Google Gemini API"]
    C --> L["Assessment Contract Validation - Python"]
    L --> M["Consolidated Assessment Report"]
    H --> N["Annotated Video and Computational Evidence"]
    M --> O["Result Delivery - n8n"]
    N --> O
    O --> B
```

### 5.1 Computational Processing Layer

Responsible for anatomical landmark detection, independent barbell tracking, repetition segmentation, movement measurements, video annotation and evidence generation.

### 5.2 Assessment Intelligence Layer

Applies reference-based AI reasoning over computationally derived measurements and selected visual evidence.

AI-generated findings are subsequently validated against structured assessment contracts and evidence requirements.

### 5.3 Workflow Orchestration Layer

Coordinates video processing, assessment request preparation, AI assessment batching, validation, consolidation and result delivery.

### 5.4 Presentation Layer

Translates computational and AI-generated outputs into an interactive consumer-facing assessment experience.

---

## 06. Tools and Technologies

### 6.1 Frontend Development

| Tool / Technology | Purpose |
|---|---|
| Figma Make | AI-assisted frontend design, development and public hosting |
| React | Interactive application components and state management |
| TypeScript | Structured frontend logic and data contracts |
| CSS | Visual presentation, video layouts and interface styling |

### 6.2 Computational Backend

| Tool / Technology | Purpose |
|---|---|
| Python 3.12 | Backend services, computational processing and assessment validation |
| MediaPipe | Anatomical landmark detection and pose estimation |
| OpenCV | Independent barbell tracking, image processing and video annotation |
| NumPy | Numerical calculations and coordinate processing |
| SciPy | Signal processing, movement segmentation and repetition detection |
| FFmpeg | Video processing and browser-compatible encoding |

### 6.3 AI and Assessment

| Tool / Technology | Purpose |
|---|---|
| Google Gemini | Reference-based AI reasoning and feedback generation |
| JSON-Based Assessment Skill | Independently maintained assessment criteria and evidence requirements |
| Structured Assessment Validation | Validation of AI-generated findings and associated evidence |

### 6.4 Workflow Orchestration and Infrastructure

| Tool / Technology | Purpose |
|---|---|
| n8n | End-to-end workflow orchestration, AI assessment batching and result delivery |
| Docker | Local containerised hosting of n8n |
| ngrok | HTTPS tunnelling between the published Figma Make frontend and locally hosted n8n |
| Local File System | Storage of recordings, evidence and generated assessment artefacts |
| Apple Silicon Mac | Local execution of the computational backend and supporting infrastructure |

### 6.5 AI-Assisted Product Development

| Tool | Purpose |
|---|---|
| ChatGPT | Product conceptualisation, architecture development, technical implementation, debugging, validation and documentation |
| Figma Make | AI-assisted consumer-facing application development, supplemented by manual frontend source modifications |

### 6.6 Deployment Configuration

| Component | Hosting Environment |
|---|---|
| Consumer-Facing Frontend | Publicly hosted through Figma Make |
| n8n Workflow Orchestration | Locally hosted within Docker |
| Python Computational Backend | Locally hosted |
| Assessment Artefacts | Local file system |
| AI Reasoning | Externally hosted Google Gemini API |
| Frontend-to-Backend Connectivity | ngrok HTTPS tunnel |

The published Figma Make application communicates with n8n through ngrok. The locally hosted n8n environment orchestrates computational processing through the Python backend, communicates with the Gemini API and coordinates the delivery of generated results to the frontend.

This configuration enables end-to-end product validation without requiring fully cloud-hosted production infrastructure.

---

## 07. Key Product and Architectural Decisions

### 7.1 Evidence Before Interpretation

Numerical measurements and visual evidence are generated before AI-based assessment, reducing reliance on unsupported AI observations.

### 7.2 Independent Barbell and Anatomical Tracking

Barbell tracking is not inferred exclusively from anatomical landmarks. Independent tracking provides an additional source of movement evidence.

### 7.3 Independently Maintained Assessment Skill

Assessment instructions are separated from computational processing, allowing the assessment framework to be refined independently of the underlying product architecture.

### 7.4 Structured AI Output Validation

AI-generated findings are validated against recognised criterion identifiers, permitted outcomes, expected assessment structures and supporting evidence requirements.

### 7.5 Explicit Uncertainty

Insufficient evidence results in a Cannot Assess outcome rather than an unsupported positive or negative technique judgement.

### 7.6 Computational Heuristics vs Assessment Standards

Engineering heuristics used for tracking and movement segmentation are distinguished from technique assessment standards derived from the supplied reference material.

### 7.7 Evidence-Linked Consumer Experience

Assessment findings are connected to supporting visual evidence, enabling users to inspect the relevant movement rather than relying exclusively on generated explanations.

### 7.8 Cost-Conscious Infrastructure

Locally hosted computational processing and workflow orchestration reduce the need for cloud infrastructure during MVP development.

### 7.9 Principal Trade-Offs

| Decision | Benefit | Trade-Off |
|---|---|---|
| Two-dimensional pose estimation | Accessible single-camera input | Limited anatomical and spatial interpretation |
| Independent barbell plate tracking | Additional movement evidence | Plate centre remains a computational proxy |
| Conservative assessment validation | Reduces unsupported conclusions | Higher proportion of Cannot Assess outcomes |
| Local infrastructure | Lower infrastructure requirements and easier inspection | Limited continuous public availability |
| Synchronous assessment processing | Simpler MVP orchestration | Limited scalability and granular progress reporting |
| Structured JSON outputs | Machine-readable, traceable assessment data | Less accessible than consumer-oriented PDF reports |

---

## 08. Testing and Validation

The application was tested using three separate recordings through the published consumer-facing interface.

| Test Recording | Objective |
|---|---|
| Original Recording | Baseline end-to-end functionality and evidence generation |
| Test Recording 01 | Processing of additional footage |
| Test Recording 02 | Processing under different recording conditions |

All three recordings were successfully processed through the application.

### 8.1 Baseline Computational Results

| Parameter | Observed Result |
|---|---|
| Video Resolution | 270 × 480 pixels |
| Frame Rate | 30 FPS |
| Frames Analysed | 236 |
| Frames with Anatomical Pose Detection | 236 |
| Frames with Barbell Plate Tracking | 236 |
| Candidate Repetitions Detected | 2 |
| Assessment Findings Returned | 37 |

### 8.2 Baseline Assessment Outcomes

One completed consumer-facing baseline assessment returned:

| Assessment Outcome | Findings |
|---|---|
| Meets Standard | 2 |
| Does Not Meet Standard | 0 |
| Cannot Assess | 35 |
| Total | 37 |

The high proportion of Cannot Assess outcomes reflects the conservative assessment validation approach and the limitations of available evidence.

This demonstrates assessment completeness and uncertainty handling, but also identifies a significant opportunity to improve the coverage of reliably assessable technique criteria.

### 8.3 Functional Validation

| Capability | Observed Status |
|---|---|
| Video selection and upload | Functional |
| Published frontend-to-backend connectivity | Functional |
| Computational video processing | Functional |
| Repetition detection | Functional |
| Independent barbell tracking | Functional |
| Reference-based AI assessment | Functional |
| Assessment report delivery | Functional |
| Annotated video retrieval and playback | Functional |
| Evidence-linked navigation | Functional |
| Downloadable assessment artefacts | Functional |
| Processing of additional recordings | Functional |
| Granular processing status synchronisation | Partially Implemented |
| Independent biomechanical accuracy validation | Not Established |

Successful processing and tracking coverage do not independently establish anatomical accuracy or technique assessment correctness.

The recorded product demonstration illustrates the end-to-end experience across all three recordings.

---

## 09. AI-Assisted Development and Human Oversight

The product was conceived, designed and developed through an AI-assisted development workflow.

Generative AI was leveraged for computational pipeline development, technical implementation, frontend development, assessment instruction formulation, debugging and documentation.

Human oversight was exercised through:

- Product requirements and scope definition.
- Architecture and technology selection.
- Assessment reference interpretation.
- Definition of evidence and uncertainty requirements.
- Inspection of intermediate computational outputs.
- Manual workflow configuration and validation.
- Identification and correction of AI-generated implementation errors.
- Manual frontend source modifications.
- End-to-end integration and product testing.
- User experience refinement.

### 9.1 Python Environment Compatibility

An initial AI-generated dependency configuration encountered compatibility issues with the existing Python environment.

Following human intervention, the execution environment was migrated to Python 3.12, enabling the required computational pipeline to operate successfully.

### 9.2 Barbell Tracking Refinement

The initial barbell tracking implementation lost tracking continuity during critical movement phases, including the estimated bottom positions of the baseline recording.

Inspection of intermediate tracking outputs revealed the issue. The tracking approach was subsequently revised.

| Metric | Initial Implementation | Revised Implementation |
|---|---|---|
| Frames with Barbell Tracking | 208 / 236 | 236 / 236 |
| Tracking Coverage | 88.1% | 100% |

Tracking coverage represents the availability of tracking estimates and does not independently establish tracking accuracy.

### 9.3 AI Assessment Reliability

Initial AI-generated assessment responses included incomplete evidence references and technique conclusions unsupported by the available visual evidence.

The assessment validation framework was strengthened to improve traceability, enforce conservative evidence requirements and prevent unsupported technique judgements from being presented as definitive findings.

### 9.4 Frontend Experience Refinement

The AI-generated frontend underwent manual modifications to improve:

- Result retrieval and presentation.
- Evidence-linked navigation.
- Annotation legend presentation.
- Original and annotated video comparison.
- Video playback and portrait-oriented video display.
- Downloadable assessment artefacts.

These iterations demonstrate the importance of human oversight in inspecting, validating and correcting AI-generated implementation decisions throughout the product development lifecycle.

---

## 10. Development Effort and Cost

The MVP was developed using an AI-assisted, iterative implementation approach, with development effort distributed across:

- Product conceptualisation and requirement interpretation.
- Computational environment configuration.
- Computer vision pipeline development.
- Assessment skill development.
- AI assessment integration and validation.
- Workflow orchestration.
- Consumer-facing application development.
- End-to-end integration, testing and refinement.
- Product documentation and demonstration preparation.

The implementation prioritised locally hosted computational processing and orchestration to minimise incremental infrastructure expenditure. The only costs incurred were those associated with the ChatGPT and Figma Make subscriptions. No additional expenditure was incurred for API usage, computational processing, workflow orchestration, hosting or infrastructure.

---

## 11. Known Limitations and MVP Scope Deviations

### 11.1 Granular Processing Status Updates

The frontend includes a six-stage processing status indicator beneath the Analyse Squat action.

While the underlying assessment processing is operational, the individual frontend indicators are not currently synchronised with real-time backend execution milestones.

Consequently, their progression may not accurately reflect the actual processing stage at a given moment.

Granular backend-to-frontend progress reporting remains outside the current implemented MVP scope.

### 11.2 Assessment Coverage

The conservative assessment validation approach can result in a substantial proportion of findings being classified as Cannot Assess.

Although this reduces unsupported conclusions, it limits the immediate actionable value delivered across certain technique criteria.

Improving reliable assessment coverage is a key product development opportunity.

### 11.3 Computational and Biomechanical Limitations

- Two-dimensional pose estimation from single-camera footage.
- Sensitivity to camera perspective, recording quality, lighting and occlusion.
- Joint-centre estimates that cannot independently establish anatomical squat depth.
- Barbell plate centre and midfoot measurements that represent computational proxies.
- Limited assessment of bilateral movement and transverse-plane mechanics.
- Inability to reliably establish muscle recruitment and breathing mechanics.
- Repetition detection based on computational segmentation heuristics.
- Absence of independently validated biomechanical ground truth.

### 11.4 Infrastructure and Availability

The computational backend and n8n orchestration environment are hosted locally.

Continuous public availability, scalable cloud infrastructure and automated infrastructure management have not been implemented.

### 11.5 Processing Architecture

The current application follows a synchronous assessment request-response model.

Persistent job queues, background processing, resumable assessments, comprehensive automated retries and concurrent workload management remain outside the implemented MVP scope.

### 11.6 Authentication and Data Governance

User authentication, account management, role-based access controls, secure multi-user artefact delivery and automated data retention policies are outside the current implementation.

The application is intended for controlled demonstration purposes using non-sensitive recordings.

### 11.7 Additional Assessment Report Formats

Annotated video and structured JSON report downloads are supported.

Consumer-oriented PDF reports and Excel assessment workbooks remain outside the current MVP.

### 11.8 Responsible Use

The application provides evidence-grounded technique observations rather than definitive biomechanical or medical conclusions.

It does not provide medical advice, injury diagnosis or a substitute for professional coaching.

---

## 12. Future Product Roadmap

The following represents a proposed roadmap beyond the current MVP.

### Horizon 1 – MVP Experience and Reliability

- Granular processing status synchronisation.
- Improved recording suitability assessment.
- Enhanced processing failure handling.
- Improved assessment coverage.
- Consumer-friendly PDF and Excel reports.
- More robust barbell tracking.

### Horizon 2 – Assessment Intelligence and Validation

- Improved anatomical contour detection for squat depth assessment.
- Camera calibration and perspective correction.
- Expert-labelled validation datasets.
- Improved biomechanical measurement reliability.
- Expert-led validation of reference-based assessment findings.

### Horizon 3 – Product Expansion and Scalability

- Multi-angle and three-dimensional movement assessment.
- Persistent user profiles and assessment history.
- Longitudinal movement comparison and progress tracking.
- Secure and authenticated artefact delivery.
- Scalable cloud-based processing infrastructure.

---

**Designed and Developed by Aditi Moudgalya**

*Hiring Assessment Submission for a Product Role at Novulis*
