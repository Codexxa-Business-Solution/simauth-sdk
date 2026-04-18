# SimAuth SDK — AI-Powered Simulator Scenario Authoring Tool

<div align="center">
  <p align="center">
    <img src="https://img.shields.io/badge/Python-3.10+-blue" alt="Python">
    <img src="https://img.shields.io/badge/AI-Scenario%20Generation-green" alt="AI">
    <img src="https://img.shields.io/badge/LLM-GPT-4-orange" alt="LLM">
    <img src="https://img.shields.io/badge/Format-JSON-orange" alt="JSON">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
  </p>
  <p align="center">
    <h3>AI-Powered Scenario Authoring for Training Simulators</h3>
    <p>Built by <a href="https://codexxa.in" target="_blank">Codexxa Business Solutions Pvt Ltd</a> — India's Premier Simulator Development Company</p>
    <p>Python • OpenAI/GPT-4 • Scenario Generation • Branching Logic • SCORM Export</p>
  </p>
</div>

---

## 🚀 Overview

**SimAuth SDK** is an AI-powered scenario authoring platform that enables Subject Matter Experts (SMEs) to create training simulator scenarios without writing code. Using advanced LLM technology, SimAuth transforms natural language descriptions into complete simulation scripts with branching logic, scoring rubrics, and SCORM-compatible packages.

This SDK is the cornerstone of Codexxa's simulator development pipeline — reducing scenario creation time from weeks to hours. Built for Unity, Unreal Engine, WebGL (Three.js/Babylon.js), and any other simulation platform that consumes JSON-based scenario definitions.

### Why SimAuth SDK?

- **AI-Generated Scenarios** — Describe your scenario in plain English, get a complete script
- **Branching Logic Engine** — Visual if-then branching with 50+ possible end states
- **Scoring Rubric Generator** — AI creates performance assessment criteria automatically
- **SCORM/xAPI Export** — One-click export for LMS integration (Moodle, SAP, Cornerstone)
- **Multi-Platform Output** — Generates JSON for Unity, Unreal, Three.js, or custom engines
- **Version Control** — Built-in scenario versioning with diff and rollback
- **Collaboration** — Multiple SMEs can work on scenarios simultaneously
- **Hindi/English Support** — Create scenarios in Hindi, Tamil, Telugu, Marathi

---

## 🎯 Key Features

### 1. AI Scenario Generation

```python
from simauth import SimAuth, ScenarioTemplate, BranchingEngine

# Initialize SimAuth with your LLM provider
simauth = SimAuth(
    llm_provider='openai',  # 'openai' | 'anthropic' | 'ollama' | 'azure'
    api_key=os.environ.get('OPENAI_API_KEY'),
    model='gpt-4-turbo',
    temperature=0.7
)

# Generate a complete industrial safety scenario from description
scenario = await simauth.generate_scenario(
    description="""
    Industrial safety training for electrical workers in a manufacturing plant.
    
    Context:
    - Target: Electricians and maintenance workers
    - Industry: Manufacturing (automotive components)
    - Location: Pune factory floor
    - Compliance: OSHA 1910, Indian Factory Act
    
    Required scenarios:
    1. Lockout/Tagout (LOTO) procedures before maintenance
    2. Working on live equipment (when de-energizing is not possible)
    3. Electrical fire emergency response
    4. PPE selection for different voltage levels
    
    Difficulty: Intermediate (workers with 1-3 years experience)
    Duration: Each scenario 10-15 minutes
    Assessment: Pass/Fail with detailed scoring
    """,
    output_format='unity',  # 'unity' | 'unreal' | 'threejs' | 'generic'
    include_branching=True,
    include_scoring=True,
    include_feedback=True,
    language='en'
)

print(f"Generated {len(scenario.scenes)} scenes")
print(f"Total decision points: {scenario.decision_count}")
print(f"Possible end states: {scenario.end_state_count}")
print(f"Scoring criteria: {len(scenario.scoring_criteria)} items")
```

### 2. Branching Logic Engine

```python
from simauth import BranchingEngine, DecisionNode, Condition

# Define branching scenario for corporate compliance training
branching = BranchingEngine(
    scenario_name='Bank Customer Service Compliance',
    max_depth=5,
    allow_loops=False
)

# Add decision nodes with conditions
branching.add_node(
    node_id='intro',
    type='start',
    description='Customer approaches counter with complaint',
    options=[
        {'id': 'greet_friendly', 'text': 'Greet warmly and offer seat', 'points': 10},
        {'id': 'greet_neutral', 'text': 'Acknowledge but continue working', 'points': 5},
        {'id': 'ignore', 'text': 'Ignore customer', 'points': -10}
    ]
)

# Branch based on customer emotional state
branching.add_node(
    node_id='angry_customer',
    type='branch',
    condition=Condition(
        attribute='customer.emotional_state',
        operator='equals',
        value='angry'
    ),
    true_node='calm_down_protocol',
    false_node='standard_protocol'
)

# Add scoring logic
branching.add_scoring_rule(
    trigger='greet_friendly',
    effects=[
        {'metric': 'customer_satisfaction', 'delta': 15},
        {'metric': 'compliance_score', 'delta': 5},
        {'metric': 'time_taken', 'delta': 2}  # minutes
    ]
)

# Generate scenario graph
graph = branching.generate_graph(format='cytoscape')  # For visualization
print(f"Graph has {len(graph.nodes)} nodes and {len(graph.edges)} edges")
```

### 3. Auto-Generated Scoring Rubrics

```python
from simauth import ScoringRubric, AssessmentCriteria, PerformanceLevel

# AI-generated scoring rubric for medical procedure simulator
rubric = await simauth.generate_scoring_rubric(
    procedure='Laparoscopic Cholecystectomy (Gallbladder Removal)',
    difficulty='advanced',
    include_criteria=[
        'time_to_complete',
        'instrument_precision',
        'anatomical_accuracy',
        'complication_avoidance',
        'communication_with_team',
        'hysteresis_handling'
    ],
    grading_scheme='competency_based'  # 'rubric' | 'competency_based' | 'holistic'
)

print("Generated Rubric:")
print(f"- Total criteria: {len(rubric.criteria)}")
print(f"- Weight distribution: {rubric.weights}")
print(f"- Pass threshold: {rubric.pass_threshold}%")

# Show detailed criteria
for criterion in rubric.criteria:
    print(f"\n{criterion.name}:")
    print(f"  Excellent (A): {criterion.excellent_description}")
    print(f"  Proficient (B): {criterion.proficient_description}")
    print(f"  Developing (C): {criterion.developing_description}")
    print(f"  Weight: {criterion.weight}%")
```

### 4. SCORM/xAPI Export

```python
from simauth import SCORMExporter, xAPIExporter, LMSConfig

# Export scenario as SCORM package
exporter = SCORMExporter(
    output_version='2004-4th-edition',
    schema='cmi'
)

scorm_package = exporter.create_package(
    scenario=scenario,
    config={
        'title': 'Industrial Safety Training - Electrical',
        'version': '1.0.0',
        'mastery_score': 80,
        'time_limit': 3600,  # 60 minutes
        'max_attempts': 3,
        'prerequisites': None,
        'launch_url': 'index.html',
        'interaction_types': ['choice', 'sequencing', 'matching']
    },
    metadata={
        'author': 'Codexxa Business Solutions',
        'organization': 'AutoParts Manufacturing Ltd',
        'classification': 'safety-training',
        'keywords': ['electrical', 'safety', 'LOTO', 'OSHA', 'manufacturing']
    }
)

# Export for specific LMS
xapi = xAPIExporter()
lms_config = LMSConfig(
    platform='moodle',  # 'moodle' | 'sap_successfactors' | 'cornerstone' | 'custom'
    endpoint='https://lms.autoparts.com/data/xAPI/',
    auth={
        'type': 'oauth2',
        'client_id': 'simauth-client',
        'client_secret': os.environ.get('LMS_SECRET')
    }
)

xapi_package = xapi.create_package(
    scenario=scenario,
    lms=lms_config,
    statements=[
        'cmi.score.raw',
        'cmi.score.min',
        'cmi.score.max',
        'cmi.success',
        'cmi.completion',
        'xapi.trace.interaction'
    ]
)

print(f"SCORM package size: {scorm_package.size_mb} MB")
print(f"xAPI statements: {xapi_package.statement_count}")
```

---

## 🏭 Industrial Use Cases

### Use Case 1: Manufacturing Safety Simulator

```python
# Generate complete industrial safety simulator content
safety_scenario = await simauth.generate_scenario(
    description="""
    Chemical handling safety training for workers in a pesticide manufacturing plant.
    
    Scenarios to cover:
    1. Identifying hazardous chemicals ( MSDS reading)
    2. Selecting correct PPE for chemical type
    3. Responding to chemical spill
    4. Safe handling and storage procedures
    
    Hazards: Organophosphate pesticides, solvents, corrosive acids
    Workers: Unskilled laborers (literacy may be limited)
    Language: Hindi and Marathi (Maharashtra facility)
    """,
    target_platform='webgl',
    compliance=['Factory Act 1948', 'BIS 14489', 'OSHA'],
    include_visual_aids=True,
    include_audio_narration=True,
    localise_for=['hi', 'mr']
)

# Generate assessment quiz
assessment = await simauth.generate_assessment(
    topic='chemical_safety',
    question_types=['multiple_choice', 'image_based', 'scenario_response'],
    difficulty_distribution={'easy': 30, 'medium': 50, 'hard': 20},
    count=50,
    language='hi'
)
```

### Use Case 2: Banking Compliance Simulator

```python
# Corporate compliance training for bank employees
compliance_scenario = await simauth.generate_scenario(
    description="""
    RBI compliance training for customer service representatives at a public sector bank.
    
    Customer scenarios:
    1. Customer asking about KYC document requirements
    2. Customer requesting account closure with outstanding balance
    3. Customer complaining about incorrect transaction
    4. Customer insisting on bypassing AML verification
    
    Compliance areas: KYC/AML, Fair Practices Code, Customer Service Standards
    Trainee profile: 2-5 years experience, graduates
    Evaluation: Supervisor can override AI scoring
    """,
    branching_depth=4,
    end_states=25,
    scoring_weights={
        'compliance_adherence': 40,
        'customer_satisfaction': 30,
        'procedural_accuracy': 20,
        'time_efficiency': 10
    }
)

# Generate NPC dialogue for customer simulation
npc_config = {
    'personality_types': ['cooperative', 'confused', 'aggressive', 'rushed'],
    'emotional_states': ['calm', 'anxious', 'frustrated', 'impatient'],
    'language_style': 'formal_hindi'  # Mix of Hindi and English (Hinglish)
}

npc_dialogue = await simauth.generate_npc_script(
    scenario=compliance_scenario,
    customer_personality='aggressive',
    scenario_type='compliance_standoff',
    max_turns=15,
    generate_responses=True
)
```

### Use Case 3: Medical Training Simulator

```python
# AI patient engine for nursing college
medical_scenario = await simauth.generate_scenario(
    description="""
    Patient communication training for nursing students.
    
    Patient cases:
    1. Elderly patient with diabetes, reluctant to take insulin
    2. Young mother anxious about vaccination side effects
    3. Worker with back pain seeking medical leave certification
    
    Skills to assess:
    - Empathy demonstration
    - Clear communication
    - Patient education
    - Documentation accuracy
    
    AI patient should respond to trainee approach and adapt based on communication style.
    """,
    include_ai_patient=True,
    ai_patient_config={
        'conditions': ['diabetes_management', 'vaccine_hesitancy', 'chronic_pain'],
        'personalities': ['anxious', 'denial', 'compliant', 'demanding'],
        'age_range': ['35-75'],
        'local_language': 'ta'  # Tamil
    }
)
```

---

## 🔧 Technical Architecture

### Scenario JSON Schema

```json
{
  "schema_version": "2.0",
  "metadata": {
    "id": "scenario-uuid",
    "name": "Industrial Safety - Electrical",
    "version": "1.0.0",
    "author": "SimAuth SDK",
    "created_at": "2024-01-15T10:30:00Z",
    "platform": "unity",
    "compliance": ["SCORM2004", "xAPI"]
  },
  "configuration": {
    "difficulty_levels": ["basic", "intermediate", "advanced", "expert"],
    "scoring_method": "competency_based",
    "allow_replay": true,
    "time_limits": {
      "total": 3600,
      "per_scene": 900
    }
  },
  "scenes": [
    {
      "id": "scene-001",
      "type": "instruction",
      "content": "Welcome to the electrical safety training simulator...",
      "assets": {
        "video": "intro_safety.mp4",
        "audio_narration": "en/intro_hi.mp3"
      }
    },
    {
      "id": "scene-002",
      "type": "interaction",
      "situation": {
        "description": "Worker approaches electrical panel for maintenance",
        "environment": "factory_floor",
        "hazards": ["high_voltage", "arc_flash", "locked_equipment"],
        "time_pressure": false
      },
      "decision_points": [
        {
          "id": "dp-001",
          "prompt": "What is your first action?",
          "options": [
            {
              "id": "opt-001",
              "text": "Begin work immediately",
              "points": -20,
              "next_scene": "scene-penalty-001",
              "feedback": "INCORRECT: Always follow LOTO procedures"
            },
            {
              "id": "opt-002", 
              "text": "Check if equipment is de-energized",
              "points": 10,
              "next_scene": "scene-003"
            }
          ],
          "required_for_completion": true
        }
      ],
      "scoring": {
        "criteria": [
          {"metric": "procedure_adherence", "weight": 0.4},
          {"metric": "safety_awareness", "weight": 0.3},
          {"metric": "time_efficiency", "weight": 0.2},
          {"metric": "communication", "weight": 0.1}
        ],
        "thresholds": {
          "excellent": 90,
          "proficient": 75,
          "developing": 60,
          "inadequate": 0
        }
      }
    }
  ],
  "ai_patients": [
    {
      "id": "patient-001",
      "condition": "diabetes_management",
      "personality": "anxious",
      "backstory": "65-year-old retired teacher, recently diagnosed with Type 2 diabetes...",
      "communication_style": "formal_british_english",
      "talking_points": ["fear_of_injections", "dietary_restrictions", "family_history"],
      "response_templates": {
        "empathetic_approach": {
          "responses": ["That's a good question...", "I understand your concern..."],
          "next_hint": "Continue with patient education"
        },
        "dismissive_approach": {
          "responses": ["I don't want to talk about this", "Just give me the medicine"],
          "next_hint": "Escalate scenario to conflict resolution"
        }
      }
    }
  ],
  "analytics": {
    "events_to_track": [
      "scene_entered",
      "decision_made",
      "time_spent",
      "score_changed",
      "hint_requested",
      "feedback_viewed"
    ],
    "xapi_verbs": [
      "initialized", "interacted", "completed", "passed", "failed", "suspended"
    ]
  }
}
```

---

## 🧠 AI-Powered Features

### Adaptive Difficulty Engine

```python
from simauth import AdaptiveDifficulty, PerformanceTracker

adaptive = AdaptiveDifficulty(
    base_difficulty='intermediate',
    min_difficulty='basic',
    max_difficulty='expert',
    adjustment_threshold=0.15  # Adjust after 15% performance change
)

# Track performance in real-time
tracker = PerformanceTracker()

tracker.record_decision(
    scene_id='scene-003',
    decision_id='dp-001',
    response_time=45.2,  # seconds
    points_earned=8,
    points_possible=10,
    hints_used=0,
    errors=[
        {'type': 'minor', 'description': 'Skipped voltage check'}
    ]
)

# Get current performance score
performance = tracker.get_performance(
    timeframe='current_session',
    metrics=['accuracy', 'speed', 'error_rate', 'hint_usage']
)

print(f"Performance Score: {performance.composite_score}")
print(f"Accuracy: {performance.accuracy}%")
print(f"Recommended Difficulty: {performance.recommended_difficulty}")

# Adjust scenario difficulty based on performance
adjusted_scenario = await adaptive.adjust_scenario(
    scenario=scenario,
    current_performance=performance,
    adaptation_strategy='smooth'  # 'smooth' | 'abrupt' | 'gradual'
)
```

### LLM-Powered Scenario Generation

```python
from simauth import LLMScenarioGenerator, PromptTemplate

# Configure LLM for scenario generation
generator = LLMScenarioGenerator(
    provider='openai',
    model='gpt-4-turbo',
    system_prompt="""
    You are an expert instructional designer for training simulators.
    Generate realistic, immersive scenarios with:
    - Clear learning objectives
    - Logical branching that leads to meaningful outcomes
    - Realistic dialogue and interactions
    - Accurate technical details for the domain
    - Appropriate difficulty progression
    
    Include branching logic, scoring rubrics, and feedback mechanisms.
    Output in the specified JSON schema format.
    """
)

# Generate scenario from template
result = await generator.generate_from_template(
    template=ScenarioTemplate.INDUSTRIAL_SAFETY,
    parameters={
        'industry': 'automotive_manufacturing',
        'topic': 'forklift_operation',
        'complexity': 'intermediate',
        'include_emergency_scenarios': True,
        'ai_adaptive': True,
        'max_scenes': 20
    }
)

# Generate branching story from scratch
creative_result = await generator.generate_creative(
    prompt="""
    Create a training scenario for a bank teller handling an irate customer 
    who insists on bypassing KYC verification for a large cash withdrawal.
    The customer is emotionally manipulative and uses various tactics:
    - Threats to close account
    - Mentioning influence with senior management
    - Playing on sympathy ("I'm in a hurry for hospital")
    
    Include at least 3 decision points with branching outcomes,
    and show how different responses lead to different compliance scores.
    """,
    format='unity'
)
```

---

## 📦 Platform Integration

### Unity Integration

```python
from simauth.exporters import UnityExporter

unity = UnityExporter(
    output_path='./unity_project/Assets/Scenarios',
    namespace='Codexxa.Scenarios',
    scriptable_object_format=True
)

# Export scenario as Unity ScriptableObjects
unity.export(
    scenario=scenario,
    include_monobehaviours=True,
    generate_csharp_classes=True,
    setup_scene_template=True
)

# Generate scenario loader component
loader = unity.generate_loader(
    scenario_id='industrial_safety_electrical',
    load_method='async',  # 'sync' | 'async'
    caching=True
)
```

### Unreal Engine Integration

```python
from simauth.exporters import UnrealExporter

unreal = UnrealExporter(
    output_path='./unreal_project/Content/Scenarios',
    blueprint_folder='/Game/Scenarios'
)

unreal.export(
    scenario=scenario,
    output_format='blueprint',  # 'blueprint' | 'c++'
    generate_data_tables=True,
    create_widgets=True
)
```

### WebGL/Three.js Integration

```python
from simauth.exporters import WebGLExporter

webgl = WebGLExporter(
    output_path='./webgl/public/scenarios',
    framework='threejs'  # 'threejs' | 'babylonjs' | 'aframe'
)

webgl.export(
    scenario=scenario,
    bundle_as_standalone=True,
    include_minimap=True,
    enable_accessibility=True
)
```

---

## 🛠️ Quick Start

### Installation

```bash
pip install simauth-sdk

# For LLM support
pip install simauth-sdk[openai]  # OpenAI GPT-4
pip install simauth-sdk[anthropic]  # Anthropic Claude
pip install simauth-sdk[all]  # All providers
```

### Basic Usage

```python
from simauth import SimAuth

# Initialize
simauth = SimAuth(api_key='your-api-key')

# Generate scenario from description
scenario = simauth.generate_scenario(
    description="Safety training for forklift operators in a warehouse",
    output_format='json'
)

# Export for your platform
simauth.export(
    scenario=scenario,
    platform='unity',
    output_path='./scenarios/forklift_safety.json'
)

print("Scenario generated and exported!")
```

---

## 📋 SDK API Reference

### Core Classes

| Class | Description |
|-------|-------------|
| `SimAuth` | Main SDK class for scenario generation |
| `BranchingEngine` | Visual if-then branching logic builder |
| `ScoringRubric` | AI-generated performance assessment |
| `SCORMExporter` | SCORM 2004 package creation |
| `xAPIExporter` | xAPI statement generation |
| `AdaptiveDifficulty` | Real-time difficulty adjustment |
| `LLMScenarioGenerator` | LLM-powered scenario creation |
| `UnityExporter` | Unity-specific export |
| `UnrealExporter` | Unreal Engine export |
| `WebGLExporter` | Three.js/Babylon.js export |

---

## 📚 Related SDKs from Codexxa

| SDK | Description |
|-----|-------------|
| **[MedSim AI SDK](https://github.com/Codexxa-Business-Solution/medsim-ai-sdk)** | AI patient engine for medical training |
| **[XAPIBridge SDK](https://github.com/Codexxa-Business-Solution/xapibridge-sdk)** | SCORM/xAPI/LTI integration |
| **[Physicore SDK](https://github.com/Codexxa-Business-Solution/physicore-sdk)** | Real-time physics simulation engine |
| **[TrainNet SDK](https://github.com/Codexxa-Business-Solution/trainnet-sdk)** | Multi-user collaborative training network |
| **[IndusSim SDK](https://github.com/Codexxa-Business-Solution/indussim-sdk)** | Industrial training simulator |

---

## 💼 Enterprise Solutions

Codexxa Business Solutions Pvt Ltd specializes in:

- **Simulator Development** — Unity, Unreal Engine, WebGL-based training simulators
- **AI-Powered Scenarios** — GPT-4 driven adaptive training content
- **Medical Simulation** — Surgical training with AI patients
- **Industrial Safety** — OSHA-compliant training systems
- **Defense Training** — Weapons and tactical simulators

### Contact Us

- **Website:** [codexxa.in](https://codexxa.in)
- **Simulator Solutions:** [codexxa.in/simulator-development](https://codexxa.in)
- **Contact:** [codexxa.in/contact](https://codexxa.in)

---

## 📄 License

MIT License - Copyright © 2024 [Codexxa Business Solutions Pvt Ltd](https://codexxa.in)

<div align="center">
  <strong>Built with ❤️ by <a href="https://codexxa.in" target="_blank">Codexxa Business Solutions Pvt Ltd</a></strong>
</div>