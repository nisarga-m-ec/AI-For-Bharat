# Design Document: ThinkTales AI

## Overview

ThinkTales AI is a comprehensive learning and career companion platform that transforms abstract academic concepts into engaging stories while providing intelligent career planning and progress tracking. The system architecture is designed around five core modules that work together to create a seamless learning experience.

### Core Design Principles

1. **AI-Driven Personalization**: All recommendations and content generation are powered by AI reasoning, not static templates
2. **Offline-First Architecture**: Core functionality available without constant internet connectivity
3. **Mobile-First Design**: Optimized for mobile devices with low-bandwidth considerations
4. **Explainable AI**: All AI decisions are transparent and explained to users
5. **Motivation-Centric UX**: Encouraging without creating pressure or stress

### Technology Stack Recommendations

**Frontend**:
- React Native or Flutter for cross-platform mobile app (iOS, Android, Web)
- Progressive Web App (PWA) capabilities for offline functionality
- Local storage: IndexedDB or SQLite for offline data persistence

**Backend**:
- Node.js/Express or Python/FastAPI for API services
- PostgreSQL for structured data (user profiles, progress tracking)
- MongoDB for unstructured data (stories, generated content)
- Redis for caching and session management

**AI/ML Services**:
- Large Language Model (LLM) API: OpenAI GPT-4, Anthropic Claude, or Google Gemini for story generation and content creation
- NLP Libraries: spaCy or NLTK for syllabus parsing and text analysis
- Custom ML models for skill gap analysis and roadmap optimization

**Infrastructure**:
- Cloud hosting: AWS, Google Cloud, or Azure
- CDN for static content delivery
- Background job processing: Celery or Bull for async tasks

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Mobile[Mobile App]
        Web[Web App]
        LocalDB[(Local Storage)]
    end
    
    subgraph "API Gateway"
        Gateway[API Gateway / Load Balancer]
    end
    
    subgraph "Application Services"
        Auth[Authentication Service]
        Profile[Profile Service]
        Story[Story Generation Service]
        Syllabus[Syllabus Parser Service]
        Roadmap[Roadmap Generator Service]
        Career[Career Mapping Service]
        Progress[Progress Tracker Service]
        Resume[Resume Builder Service]
    end
    
    subgraph "AI/ML Layer"
        LLM[LLM API - GPT-4/Claude]
        NLP[NLP Engine]
        SkillAnalyzer[Skill Gap Analyzer]
        RoadmapAI[Roadmap Optimizer]
    end
    
    subgraph "Data Layer"
        PostgresDB[(PostgreSQL)]
        MongoDB[(MongoDB)]
        Redis[(Redis Cache)]
    end
    
    Mobile --> LocalDB
    Web --> LocalDB
    Mobile --> Gateway
    Web --> Gateway
    Gateway --> Auth
    Gateway --> Profile
    Gateway --> Story
    Gateway --> Syllabus
    Gateway --> Roadmap
    Gateway --> Career
    Gateway --> Progress
    Gateway --> Resume
    
    Story --> LLM
    Syllabus --> NLP
    Roadmap --> RoadmapAI
    Career --> SkillAnalyzer
    
    Auth --> PostgresDB
    Profile --> PostgresDB
    Progress --> PostgresDB
    Story --> MongoDB
    Roadmap --> MongoDB
    Resume --> MongoDB
    
    Auth --> Redis
    Profile --> Redis
```

### Architecture Patterns

**1. Microservices Architecture**: Each core module is implemented as an independent service with well-defined APIs
**2. Event-Driven Updates**: Progress tracking and resume updates use event-driven architecture
**3. CQRS Pattern**: Separate read and write operations for progress tracking and analytics
**4. Cache-Aside Pattern**: Frequently accessed data (user profiles, roadmaps) cached in Redis

### Data Flow

**Story Generation Flow**:
1. Student requests concept explanation
2. Story Service retrieves concept context and student profile
3. LLM generates story with characters, scenes, and visual descriptions
4. Story stored in MongoDB and cached
5. Story delivered to client with visual outline

**Roadmap Generation Flow**:
1. Student uploads syllabus and provides schedule constraints
2. Syllabus Parser extracts topics, subtopics, and dependencies
3. Roadmap Optimizer uses AI to sequence topics and balance workload
4. Generated roadmap stored in MongoDB and local storage
5. Daily plans created and made available offline

**Progress Tracking Flow**:
1. Student completes activities (learning, quizzes, projects)
2. Progress events published to event bus
3. Progress Tracker updates completion status and metrics
4. Resume Builder listens to events and updates resume
5. Roadmap Adjuster analyzes progress and suggests modifications

## Components and Interfaces

### 1. Story Generation Service

**Purpose**: Generate engaging, narrative-based explanations for academic concepts

**Key Components**:
- `StoryGenerator`: Orchestrates story creation using LLM
- `ConceptAnalyzer`: Analyzes concept complexity and identifies key learning points
- `VisualOutlineCreator`: Generates scene descriptions and visual flow
- `StoryCache`: Caches generated stories for reuse

**Interfaces**:

```typescript
interface StoryRequest {
  conceptName: string;
  conceptDescription: string;
  studentProfile: StudentProfile;
  careerGoal: CareerGoal;
  difficultyLevel: 1 | 2 | 3 | 4 | 5;
}

interface Story {
  id: string;
  conceptName: string;
  title: string;
  characters: Character[];
  scenes: Scene[];
  visualOutline: VisualElement[];
  keyTakeaways: string[];
  relatedConcepts: string[];
  createdAt: Date;
}

interface Scene {
  sceneNumber: number;
  description: string;
  dialogue: string[];
  visualDescription: string;
  learningPoint: string;
}

interface Character {
  name: string;
  role: string;
  description: string;
}
```

**AI Integration**:
- Uses LLM with carefully crafted prompts that include:
  - Concept details and learning objectives
  - Student's career goal for relevant analogies
  - Instructions to create relatable scenarios
  - Requirements for simple, memory-friendly language

### 2. Syllabus Parser Service

**Purpose**: Intelligently parse syllabus documents and extract structured learning content

**Key Components**:
- `DocumentParser`: Handles PDF and text file parsing
- `TopicExtractor`: Uses NLP to identify topics and subtopics
- `DependencyAnalyzer`: Identifies prerequisite relationships between concepts
- `DifficultyEstimator`: Estimates difficulty level based on content analysis

**Interfaces**:

```typescript
interface SyllabusUpload {
  file: File;
  courseCode: string;
  courseName: string;
  semester: number;
}

interface ParsedSyllabus {
  id: string;
  courseName: string;
  totalTopics: number;
  topics: Topic[];
  estimatedHours: number;
  parsedAt: Date;
}

interface Topic {
  id: string;
  name: string;
  subtopics: Subtopic[];
  difficultyLevel: 1 | 2 | 3 | 4 | 5;
  estimatedHours: number;
  prerequisites: string[]; // IDs of prerequisite topics
  learningObjectives: string[];
}

interface Subtopic {
  id: string;
  name: string;
  description: string;
  estimatedMinutes: number;
}
```

**Parsing Algorithm**:
1. Extract text from PDF using OCR if needed
2. Identify section headers using pattern matching and NLP
3. Build topic hierarchy using indentation and numbering patterns
4. Analyze content complexity using keyword analysis and sentence structure
5. Infer dependencies by identifying prerequisite keywords ("requires", "builds on", etc.)

### 3. Roadmap Generator Service

**Purpose**: Create personalized, adaptive study roadmaps based on syllabus and constraints

**Key Components**:
- `RoadmapPlanner`: Orchestrates roadmap creation
- `TopicSequencer`: Determines optimal learning order
- `WorkloadBalancer`: Distributes topics across available time
- `DailyPlanGenerator`: Creates detailed daily schedules
- `AdaptiveAdjuster`: Modifies roadmap based on progress

**Interfaces**:

```typescript
interface RoadmapRequest {
  syllabusId: string;
  semesterStartDate: Date;
  semesterEndDate: Date;
  examDate: Date;
  dailyStudyHours: number;
  studentProfile: StudentProfile;
}

interface Roadmap {
  id: string;
  studentId: string;
  syllabusId: string;
  startDate: Date;
  endDate: Date;
  weeks: WeekPlan[];
  totalHours: number;
  createdAt: Date;
  lastModified: Date;
}

interface WeekPlan {
  weekNumber: number;
  startDate: Date;
  endDate: Date;
  focus: string;
  days: DailyPlan[];
  weeklyGoal: string;
}

interface DailyPlan {
  date: Date;
  totalMinutes: number;
  activities: Activity[];
  milestone: string | null;
}

interface Activity {
  type: 'learning' | 'practice' | 'project' | 'revision' | 'quiz';
  topicId: string;
  topicName: string;
  durationMinutes: number;
  resources: Resource[];
  completed: boolean;
}

interface Resource {
  type: 'video' | 'article' | 'documentation' | 'problem_set';
  title: string;
  url: string;
  estimatedMinutes: number;
}
```

**Roadmap Generation Algorithm**:
1. Calculate total available study hours
2. Allocate buffer time (20%) for revision and unexpected delays
3. Sort topics by dependencies (topological sort)
4. Distribute topics across weeks balancing difficulty
5. Generate daily plans with 60% learning, 30% practice, 10% projects
6. Insert revision sessions before major milestones
7. Schedule quizzes after concept completion

### 4. Career Mapping Service

**Purpose**: Connect academic concepts to career goals and provide relevant guidance

**Key Components**:
- `CareerKnowledgeBase`: Database of career paths and required skills
- `ConceptMapper`: Maps syllabus topics to career relevance
- `SkillExtractor`: Identifies skills from concepts and activities
- `GuidanceEngine`: Provides timeline suggestions for career preparation

**Interfaces**:

```typescript
interface CareerGoal {
  type: 'ISRO' | 'DRDO' | 'PSU' | 'SOFTWARE' | 'HIGHER_STUDIES' | 'STARTUP';
  specificRole?: string;
  targetCompanies?: string[];
  timeline: Date;
}

interface CareerMapping {
  careerGoal: CareerGoal;
  relevantConcepts: ConceptRelevance[];
  requiredSkills: SkillRequirement[];
  timeline: CareerTimeline;
}

interface ConceptRelevance {
  conceptId: string;
  conceptName: string;
  relevanceScore: number; // 0-100
  applicationAreas: string[];
  realWorldExamples: string[];
}

interface SkillRequirement {
  skillName: string;
  category: 'technical' | 'soft' | 'domain';
  priority: 'critical' | 'important' | 'nice_to_have';
  currentLevel: number; // 1-5
  requiredLevel: number; // 1-5
  gap: number;
}

interface CareerTimeline {
  phases: Phase[];
}

interface Phase {
  name: string;
  startMonth: number; // Months before graduation
  endMonth: number;
  focus: string[];
  activities: string[];
}
```

**Career Knowledge Base Structure**:
- Predefined mappings for common career paths
- Skills taxonomy with hierarchical relationships
- Industry-specific requirements and trends
- Timeline templates for different career goals


### 5. Progress Tracker Service

**Purpose**: Monitor student learning activities, performance, and identify weak areas

**Key Components**:
- `ActivityLogger`: Records all learning activities
- `PerformanceAnalyzer`: Analyzes quiz scores and completion rates
- `WeakAreaDetector`: Identifies topics needing additional focus
- `MetricsCalculator`: Computes success metrics

**Interfaces**:

```typescript
interface ProgressEvent {
  studentId: string;
  eventType: 'concept_completed' | 'quiz_taken' | 'project_completed' | 'activity_logged';
  timestamp: Date;
  data: ConceptCompletion | QuizResult | ProjectCompletion | ActivityLog;
}

interface ConceptCompletion {
  conceptId: string;
  conceptName: string;
  timeSpentMinutes: number;
  confidence: 1 | 2 | 3 | 4 | 5;
}

interface QuizResult {
  quizId: string;
  conceptId: string;
  score: number; // 0-100
  totalQuestions: number;
  correctAnswers: number;
  timeSpentMinutes: number;
  weakTopics: string[];
}

interface ProjectCompletion {
  projectId: string;
  projectName: string;
  description: string;
  skillsUsed: string[];
  githubUrl?: string;
  completionDate: Date;
}

interface ActivityLog {
  activityType: 'learning' | 'practice' | 'project' | 'revision';
  topicId: string;
  durationMinutes: number;
}

interface StudentProgress {
  studentId: string;
  totalConceptsCompleted: number;
  totalTimeSpentHours: number;
  averageQuizScore: number;
  weakAreas: WeakArea[];
  skillProgress: SkillProgress[];
  completionRate: number; // 0-100
  lastUpdated: Date;
}

interface WeakArea {
  conceptId: string;
  conceptName: string;
  quizScores: number[];
  averageScore: number;
  attemptsCount: number;
  recommendedAction: 'revision' | 'story_review' | 'practice';
}

interface SkillProgress {
  skillName: string;
  initialLevel: number;
  currentLevel: number;
  targetLevel: number;
  improvement: number;
  lastAssessed: Date;
}
```

**Progress Analysis Algorithm**:
1. Aggregate all activity logs for time-based metrics
2. Calculate rolling average for quiz performance
3. Flag topics with average score < 60% as weak areas
4. Track skill level changes through assessments
5. Compute daily completion rate against roadmap
6. Generate weekly progress reports

### 6. Resume Builder Service

**Purpose**: Automatically generate and update student resumes based on learning progress

**Key Components**:
- `SkillExtractor`: Extracts skills from completed concepts
- `ProjectFormatter`: Formats project information for resume
- `ResumeSectionManager`: Manages different resume sections
- `ResumeGenerator`: Creates formatted resume documents

**Interfaces**:

```typescript
interface LivingResume {
  studentId: string;
  personalInfo: PersonalInfo;
  education: Education[];
  skills: SkillSection;
  projects: Project[];
  experience: Experience[];
  certifications: Certification[];
  lastUpdated: Date;
  version: number;
}

interface PersonalInfo {
  name: string;
  email: string;
  phone: string;
  linkedin?: string;
  github?: string;
  portfolio?: string;
}

interface Education {
  degree: string;
  specialization: string;
  institution: string;
  graduationYear: number;
  cgpa?: number;
}

interface SkillSection {
  technical: string[];
  programming: string[];
  tools: string[];
  soft: string[];
  domain: string[];
}

interface Project {
  name: string;
  description: string;
  technologies: string[];
  duration: string;
  highlights: string[];
  url?: string;
}

interface Experience {
  role: string;
  company: string;
  duration: string;
  responsibilities: string[];
}

interface Certification {
  name: string;
  issuer: string;
  date: Date;
  credentialUrl?: string;
}

interface ResumeUpdateEvent {
  type: 'skill_added' | 'project_completed' | 'certification_earned';
  data: any;
  timestamp: Date;
}
```

**Automatic Update Logic**:
1. Listen to progress events (concept completion, project completion)
2. Extract skills from concept metadata
3. Categorize skills using predefined taxonomy
4. Add new skills to appropriate resume sections
5. Format project details with technologies and highlights
6. Maintain chronological order for experiences
7. Generate updated resume version

### 7. Skill Gap Analyzer

**Purpose**: Analyze the gap between current skills and target job requirements

**Key Components**:
- `JDParser`: Extracts skills and requirements from job descriptions
- `SkillMatcher`: Matches student skills with job requirements
- `GapCalculator`: Computes skill gaps and priorities
- `RecommendationEngine`: Suggests learning paths to close gaps

**Interfaces**:

```typescript
interface JobDescription {
  id: string;
  title: string;
  company: string;
  description: string;
  requiredSkills: string[];
  preferredSkills: string[];
  experience: string;
  rawText: string;
}

interface SkillGapAnalysis {
  studentId: string;
  jobDescriptionId: string;
  overallMatch: number; // 0-100
  criticalGaps: SkillGap[];
  importantGaps: SkillGap[];
  niceToHaveGaps: SkillGap[];
  strengths: string[];
  recommendations: LearningRecommendation[];
  estimatedTimeToReady: number; // days
}

interface SkillGap {
  skillName: string;
  required: boolean;
  currentLevel: number; // 0-5
  requiredLevel: number; // 1-5
  gap: number;
  priority: 'critical' | 'important' | 'nice_to_have';
}

interface LearningRecommendation {
  skillName: string;
  suggestedResources: Resource[];
  estimatedLearningTime: number; // hours
  practiceProblems: string[];
  projectIdeas: string[];
}
```

**Gap Analysis Algorithm**:
1. Parse JD text using NLP to extract skills
2. Normalize skill names using skill taxonomy
3. Match extracted skills with student's current skills
4. Calculate gap for each skill (required - current)
5. Prioritize based on job requirement criticality
6. Generate 30-day roadmap focusing on critical gaps
7. Estimate time to readiness based on gap size and learning velocity

### 8. Authentication and Profile Service

**Purpose**: Manage user authentication, authorization, and profile data

**Key Components**:
- `AuthManager`: Handles login, registration, and session management
- `ProfileManager`: Manages student profile data
- `PreferenceManager`: Stores user preferences and settings

**Interfaces**:

```typescript
interface StudentProfile {
  id: string;
  email: string;
  name: string;
  educationLevel: 'PU' | 'UG' | 'GRADUATING';
  degree: string;
  specialization: string;
  graduationYear: number;
  careerGoals: CareerGoal[];
  languages: string[];
  selfAssessment: SelfAssessment;
  preferences: UserPreferences;
  createdAt: Date;
}

interface SelfAssessment {
  dsa: 1 | 2 | 3 | 4 | 5;
  programming: 1 | 2 | 3 | 4 | 5;
  cloud: 1 | 2 | 3 | 4 | 5;
  systemDesign: 1 | 2 | 3 | 4 | 5;
}

interface UserPreferences {
  language: 'english' | 'hinglish';
  notificationsEnabled: boolean;
  dailyReminderTime?: string;
  theme: 'light' | 'dark' | 'auto';
}
```

## Data Models

### Database Schema Design

**PostgreSQL Tables** (Relational Data):

```sql
-- Users and Authentication
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  last_login TIMESTAMP
);

-- Student Profiles
CREATE TABLE student_profiles (
  id UUID PRIMARY KEY REFERENCES users(id),
  education_level VARCHAR(20) NOT NULL,
  degree VARCHAR(255) NOT NULL,
  specialization VARCHAR(255),
  graduation_year INTEGER NOT NULL,
  languages TEXT[],
  dsa_level INTEGER CHECK (dsa_level BETWEEN 1 AND 5),
  programming_level INTEGER CHECK (programming_level BETWEEN 1 AND 5),
  cloud_level INTEGER CHECK (cloud_level BETWEEN 1 AND 5),
  system_design_level INTEGER CHECK (system_design_level BETWEEN 1 AND 5),
  preferences JSONB,
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Career Goals
CREATE TABLE career_goals (
  id UUID PRIMARY KEY,
  student_id UUID REFERENCES student_profiles(id),
  goal_type VARCHAR(50) NOT NULL,
  specific_role VARCHAR(255),
  target_date DATE,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Syllabus
CREATE TABLE syllabi (
  id UUID PRIMARY KEY,
  student_id UUID REFERENCES student_profiles(id),
  course_name VARCHAR(255) NOT NULL,
  course_code VARCHAR(50),
  semester INTEGER,
  file_url TEXT,
  parsed_data JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Topics
CREATE TABLE topics (
  id UUID PRIMARY KEY,
  syllabus_id UUID REFERENCES syllabi(id),
  name VARCHAR(255) NOT NULL,
  difficulty_level INTEGER CHECK (difficulty_level BETWEEN 1 AND 5),
  estimated_hours DECIMAL(5,2),
  prerequisites TEXT[],
  learning_objectives TEXT[]
);

-- Progress Tracking
CREATE TABLE concept_completions (
  id UUID PRIMARY KEY,
  student_id UUID REFERENCES student_profiles(id),
  concept_id UUID REFERENCES topics(id),
  time_spent_minutes INTEGER,
  confidence_level INTEGER CHECK (confidence_level BETWEEN 1 AND 5),
  completed_at TIMESTAMP DEFAULT NOW()
);

-- Quiz Results
CREATE TABLE quiz_results (
  id UUID PRIMARY KEY,
  student_id UUID REFERENCES student_profiles(id),
  concept_id UUID REFERENCES topics(id),
  score DECIMAL(5,2) CHECK (score BETWEEN 0 AND 100),
  total_questions INTEGER,
  correct_answers INTEGER,
  time_spent_minutes INTEGER,
  taken_at TIMESTAMP DEFAULT NOW()
);

-- Activity Logs
CREATE TABLE activity_logs (
  id UUID PRIMARY KEY,
  student_id UUID REFERENCES student_profiles(id),
  activity_type VARCHAR(50) NOT NULL,
  topic_id UUID REFERENCES topics(id),
  duration_minutes INTEGER,
  logged_at TIMESTAMP DEFAULT NOW()
);
```

**MongoDB Collections** (Document Data):

```javascript
// stories collection
{
  _id: ObjectId,
  conceptId: String,
  conceptName: String,
  title: String,
  characters: [
    {
      name: String,
      role: String,
      description: String
    }
  ],
  scenes: [
    {
      sceneNumber: Number,
      description: String,
      dialogue: [String],
      visualDescription: String,
      learningPoint: String
    }
  ],
  visualOutline: [
    {
      type: String,
      description: String,
      imagePrompt: String
    }
  ],
  keyTakeaways: [String],
  relatedConcepts: [String],
  createdAt: Date,
  views: Number
}

// roadmaps collection
{
  _id: ObjectId,
  studentId: String,
  syllabusId: String,
  startDate: Date,
  endDate: Date,
  weeks: [
    {
      weekNumber: Number,
      startDate: Date,
      endDate: Date,
      focus: String,
      days: [
        {
          date: Date,
          totalMinutes: Number,
          activities: [
            {
              type: String,
              topicId: String,
              topicName: String,
              durationMinutes: Number,
              resources: [
                {
                  type: String,
                  title: String,
                  url: String,
                  estimatedMinutes: Number
                }
              ],
              completed: Boolean
            }
          ],
          milestone: String
        }
      ],
      weeklyGoal: String
    }
  ],
  totalHours: Number,
  createdAt: Date,
  lastModified: Date
}

// resumes collection
{
  _id: ObjectId,
  studentId: String,
  personalInfo: {
    name: String,
    email: String,
    phone: String,
    linkedin: String,
    github: String,
    portfolio: String
  },
  education: [
    {
      degree: String,
      specialization: String,
      institution: String,
      graduationYear: Number,
      cgpa: Number
    }
  ],
  skills: {
    technical: [String],
    programming: [String],
    tools: [String],
    soft: [String],
    domain: [String]
  },
  projects: [
    {
      name: String,
      description: String,
      technologies: [String],
      duration: String,
      highlights: [String],
      url: String
    }
  ],
  experience: [
    {
      role: String,
      company: String,
      duration: String,
      responsibilities: [String]
    }
  ],
  certifications: [
    {
      name: String,
      issuer: String,
      date: Date,
      credentialUrl: String
    }
  ],
  lastUpdated: Date,
  version: Number
}

// job_descriptions collection
{
  _id: ObjectId,
  studentId: String,
  title: String,
  company: String,
  description: String,
  requiredSkills: [String],
  preferredSkills: [String],
  experience: String,
  rawText: String,
  parsedAt: Date
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Story Generation Properties

**Property 1: Story Structure Completeness**
*For any* concept explanation request, the generated story SHALL contain all required structural elements: characters array, scenes array with scene descriptions, and visual outline.
**Validates: Requirements 1.1, 1.3**

**Property 2: Narrative Over Definition**
*For any* generated story, the content SHALL NOT contain dictionary-style definitions (patterns like "X is defined as" or "X means") and SHALL include narrative elements (character actions, scenarios, or analogies).
**Validates: Requirements 1.2**

**Property 3: Career Relevance in Stories**
*For any* technical concept and career goal pair, the generated story SHALL mention or reference the career goal or related real-world applications from that domain.
**Validates: Requirements 1.5**

### Syllabus Parsing Properties

**Property 4: File Format Acceptance**
*For any* valid PDF or text file uploaded as a syllabus, the system SHALL accept the file without format-related errors.
**Validates: Requirements 2.1**

**Property 5: Difficulty Level Assignment**
*For any* parsed topic from a syllabus, the system SHALL assign a difficulty level value between 1 and 5 (inclusive).
**Validates: Requirements 2.3**

**Property 6: Parse Error Handling**
*For any* invalid or malformed syllabus input, the system SHALL return an error response containing a descriptive message (non-empty string explaining the issue).
**Validates: Requirements 2.5**

### Roadmap Generation Properties

**Property 7: Dependency Ordering**
*For any* topic T with prerequisites P1, P2, ..., Pn in a generated roadmap, all prerequisites SHALL appear in the schedule before topic T.
**Validates: Requirements 3.2, 3.4**

**Property 8: Workload Balance**
*For any* generated roadmap, the variance in total study hours across weeks SHALL be within 30% of the mean weekly hours (no week should be drastically overloaded).
**Validates: Requirements 3.3**

**Property 9: Roadmap Structure Completeness**
*For any* generated roadmap, it SHALL contain a weeks array where each week contains a days array, and each day contains an activities array with time allocations.
**Validates: Requirements 3.6, 6.1**

**Property 10: Roadmap Adaptivity**
*For any* roadmap and progress update indicating a weak area, the system SHALL generate a modified roadmap that includes additional time allocation for the weak topic.
**Validates: Requirements 3.5**

### Skill Gap Analysis Properties

**Property 11: Skill Comparison**
*For any* student skill set and required skill set, the system SHALL produce a comparison that includes every skill from the required set with current level, required level, and gap calculation.
**Validates: Requirements 5.2, 5.3**

**Property 12: Skill Categorization**
*For any* skill in a gap analysis or resume, the system SHALL assign exactly one category from: Critical, Important, Nice-to-have (for gaps) or Technical, Programming, Tools, Soft, Domain (for resume skills).
**Validates: Requirements 5.4, 9.2**

### Learning Roadmap Properties

**Property 13: Daily Time Allocation**
*For any* generated daily plan, the total duration of all activities SHALL be between 150 and 210 minutes (approximately 3 hours with ±30 minute tolerance).
**Validates: Requirements 6.2**

**Property 14: Activity Type Distribution**
*For any* daily plan, it SHALL include at least one activity of type 'learning', at least one of type 'practice', and the time distribution SHALL roughly follow: learning ≈ 33%, practice ≈ 50%, projects ≈ 17%.
**Validates: Requirements 6.3**

**Property 15: Resource Provision**
*For any* activity in a daily plan, it SHALL have a non-empty resources array where each resource contains a title and either a URL or description.
**Validates: Requirements 6.4**

### Progress Tracking Properties

**Property 16: Progress Event Persistence**
*For any* progress event (concept completion, quiz taken, project completed, or activity logged), the system SHALL persist the event data with timestamp, student ID, and event-specific details.
**Validates: Requirements 7.1, 7.2, 7.3, 7.4**

**Property 17: Weak Area Flagging**
*For any* quiz result with score < 60%, the associated concept SHALL be flagged as a weak area in the student's progress data.
**Validates: Requirements 7.5, 14.4**

**Property 18: Weak Area Identification**
*For any* set of quiz results for a student, all topics with average score < 60% SHALL appear in the weak areas list.
**Validates: Requirements 7.6, 8.1**

### Adaptive Roadmap Properties

**Property 19: Revision Recommendations**
*For any* identified weak area, the system SHALL generate at least one revision recommendation with specific actions (re-read story, additional practice, or concept review).
**Validates: Requirements 8.2**

**Property 20: Progress-Based Adjustment**
*For any* roadmap and weekly progress data showing completion rate < 70%, the system SHALL suggest focus shifts or time redistribution in the adjustment recommendations.
**Validates: Requirements 8.3, 8.4**

**Property 21: Weekly Roadmap Updates**
*For any* roadmap with accumulated progress data spanning 7+ days, the system SHALL generate an updated version that reflects progress and adjustments.
**Validates: Requirements 8.5**

### Living Resume Properties

**Property 22: Automatic Resume Updates**
*For any* progress event (concept completion or project completion), the system SHALL extract relevant data and update the corresponding resume section (skills or projects) without manual input.
**Validates: Requirements 9.1, 9.3, 9.5**

**Property 23: Resume Structure Integrity**
*For any* resume in the system, it SHALL contain all required sections (personalInfo, education, skills, projects) with valid structure, even if some sections are empty arrays.
**Validates: Requirements 9.4**

**Property 24: Resume Completeness**
*For any* student with recorded progress, when their resume is retrieved, it SHALL include all skills extracted from completed concepts and all completed projects.
**Validates: Requirements 9.6**

### Profile Management Properties

**Property 25: Skill Level Validation**
*For any* self-assessment input, the system SHALL only accept skill level values in the range [1, 5] and SHALL reject values outside this range with a validation error.
**Validates: Requirements 10.3**

**Property 26: Profile Data Persistence**
*For any* created or updated student profile, the system SHALL persist all provided fields and SHALL retrieve the same data when the profile is queried.
**Validates: Requirements 10.5**

### Offline Functionality Properties

**Property 27: Local Storage Persistence**
*For any* generated roadmap, the system SHALL store the complete roadmap data in local storage, and the data SHALL be retrievable without network connectivity.
**Validates: Requirements 11.1**

**Property 28: Offline-Online Synchronization**
*For any* progress updates made while offline, when connectivity is restored, the system SHALL synchronize all offline changes to the server, and the server data SHALL reflect all offline updates.
**Validates: Requirements 11.4, 18.3**

### Export Properties

**Property 29: PDF Generation Completeness**
*For any* roadmap export request, the generated PDF SHALL include all weeks, all days, all activities, student profile information, and career goals from the source roadmap.
**Validates: Requirements 13.1, 13.2, 13.3**

**Property 30: PDF Generation Performance**
*For any* roadmap export request, the PDF SHALL be generated and available for download within 10 seconds of the request.
**Validates: Requirements 13.4**

### Quiz Properties

**Property 31: Quiz Availability**
*For any* concept marked as completed, the system SHALL make a quiz available for that concept.
**Validates: Requirements 14.1**

**Property 32: Immediate Score Calculation**
*For any* completed quiz submission, the system SHALL calculate the score and return it in the response within 2 seconds.
**Validates: Requirements 14.3**

**Property 33: Quiz History Persistence**
*For any* quiz taken by a student, the system SHALL store the quiz result with score, timestamp, and concept ID, and the result SHALL be retrievable in the student's quiz history.
**Validates: Requirements 14.5**

### Explainability Properties

**Property 34: Roadmap Explanation Provision**
*For any* generated roadmap, the system SHALL include explanations for topic sequencing (why topics are ordered as they are).
**Validates: Requirements 15.1**

**Property 35: Recommendation Reasoning**
*For any* focus area recommendation or plan adjustment, the system SHALL include an explanation field describing the reasoning based on progress data.
**Validates: Requirements 15.2, 15.3**

**Property 36: Skill Priority Explanation**
*For any* skill gap analysis, each skill categorized as Critical or Important SHALL have an explanation for why it is prioritized.
**Validates: Requirements 15.5**

### Language Support Properties

**Property 37: Language Consistency**
*For any* student with a selected language preference, all generated content (stories, roadmaps, recommendations) SHALL use the same language throughout.
**Validates: Requirements 16.3**

### Progress Display Properties

**Property 38: Achievement Highlighting**
*For any* progress display or summary, the system SHALL include at least one positive achievement or improvement metric (concepts completed, skills gained, or score improvements).
**Validates: Requirements 17.5**

### Data Persistence Properties

**Property 39: Automatic Save**
*For any* progress event or profile update, the system SHALL persist the data to local storage immediately (within 1 second) without requiring manual save action.
**Validates: Requirements 18.1, 18.2**

**Property 40: Cross-Device Sync**
*For any* student logging in from a different device, the system SHALL retrieve and display their latest progress data from cloud storage, matching the most recent state from any device.
**Validates: Requirements 18.4**

**Property 41: Sync Retry on Failure**
*For any* failed synchronization attempt, the system SHALL automatically retry when connectivity is restored, and SHALL eventually succeed in syncing all pending changes.
**Validates: Requirements 18.5**

### Metrics Tracking Properties

**Property 42: Completion Rate Tracking**
*For any* student with an active roadmap, the system SHALL calculate and store daily task completion rate (completed activities / total scheduled activities).
**Validates: Requirements 19.1**

**Property 43: Skill Improvement Measurement**
*For any* student with skill assessments spanning 30+ days, the system SHALL calculate the improvement (final level - initial level) for each assessed skill.
**Validates: Requirements 19.2**

**Property 44: Satisfaction Score Collection**
*For any* satisfaction survey response, the system SHALL accept and store scores only in the range [1, 5].
**Validates: Requirements 19.3**

**Property 45: Metrics Aggregation**
*For any* metrics report request, the system SHALL aggregate completion rates, skill improvements, and satisfaction scores across all active students.
**Validates: Requirements 19.4**

### Error Handling Properties

**Property 46: Comprehensive Error Messages**
*For any* error condition (operation failure, invalid input, or upload failure), the system SHALL return an error response containing: a user-friendly message explaining the issue, the specific problem type, and at least one suggested corrective action.
**Validates: Requirements 20.1, 20.2, 20.3**

**Property 47: Error Logging**
*For any* error that occurs, the system SHALL log the error details (timestamp, error type, stack trace) to the server logs while displaying a simplified message to the student.
**Validates: Requirements 20.4**

**Property 48: Graceful Failure and Data Integrity**
*For any* unexpected error during a data modification operation, the system SHALL either complete the operation fully or roll back completely (no partial updates), maintaining data consistency.
**Validates: Requirements 20.5**


## Error Handling

### Error Categories and Handling Strategies

**1. Input Validation Errors**
- **Trigger**: Invalid user input (malformed files, out-of-range values, missing required fields)
- **Handling**: 
  - Validate all inputs at API boundary
  - Return 400 Bad Request with specific field errors
  - Provide corrective guidance in error message
- **Examples**: Invalid skill level (6), unsupported file format, empty required field

**2. Parsing Errors**
- **Trigger**: Unable to parse syllabus document or job description
- **Handling**:
  - Attempt multiple parsing strategies (OCR, text extraction, pattern matching)
  - If all fail, return descriptive error indicating the issue
  - Suggest manual entry or alternative format
- **Examples**: Corrupted PDF, unrecognized document structure, non-text image

**3. AI Service Errors**
- **Trigger**: LLM API failures, timeouts, or rate limits
- **Handling**:
  - Implement retry logic with exponential backoff (3 attempts)
  - Cache successful responses to reduce API calls
  - Provide fallback responses for non-critical features
  - For critical features (story generation), queue request for later processing
- **Examples**: API timeout, rate limit exceeded, service unavailable

**4. Data Consistency Errors**
- **Trigger**: Database constraints violated, concurrent updates, orphaned references
- **Handling**:
  - Use database transactions for multi-step operations
  - Implement optimistic locking for concurrent updates
  - Validate foreign key relationships before operations
  - Roll back on any failure to maintain consistency
- **Examples**: Duplicate primary key, foreign key violation, concurrent modification

**5. Synchronization Errors**
- **Trigger**: Offline-online sync conflicts, network failures during sync
- **Handling**:
  - Implement conflict resolution strategy (last-write-wins with timestamp)
  - Queue failed sync operations for retry
  - Maintain sync status indicator for user visibility
  - Log sync failures for debugging
- **Examples**: Network timeout during sync, conflicting updates from multiple devices

**6. Resource Errors**
- **Trigger**: Insufficient storage, memory limits, file size limits
- **Handling**:
  - Enforce file size limits (10MB for syllabus uploads)
  - Implement pagination for large data sets
  - Clean up old cached data periodically
  - Provide clear error messages about limits
- **Examples**: File too large, storage quota exceeded, memory limit reached

### Error Response Format

All API errors follow a consistent format:

```typescript
interface ErrorResponse {
  error: {
    code: string; // Machine-readable error code
    message: string; // User-friendly error message
    details?: string; // Additional technical details
    field?: string; // Specific field that caused error (for validation)
    suggestions: string[]; // Corrective actions user can take
    timestamp: Date;
    requestId: string; // For support and debugging
  };
}
```

### Graceful Degradation

**Offline Mode**:
- Core features (viewing roadmap, marking tasks complete) work offline
- Non-essential features (story generation, new roadmap creation) disabled with clear messaging
- Queue operations for when connectivity returns

**AI Service Unavailable**:
- Story generation: Queue request, notify user of delay
- Roadmap generation: Use template-based fallback with disclaimer
- Skill extraction: Use keyword-based fallback

**Partial Data**:
- Display available data with indicators for missing sections
- Allow users to proceed with partial information
- Provide option to complete missing data later

### Logging and Monitoring

**Error Logging**:
- All errors logged with severity level (ERROR, WARNING, INFO)
- Include context: user ID, operation, input parameters, stack trace
- Structured logging for easy querying and analysis

**Monitoring Metrics**:
- Error rate by endpoint and error type
- API response times and timeout rates
- Sync success/failure rates
- User-facing error frequency

**Alerting**:
- Alert on error rate spikes (>5% of requests)
- Alert on critical service failures (database, AI API)
- Alert on sync failure rates (>10%)

## Testing Strategy

### Dual Testing Approach

ThinkTales AI requires both **unit testing** and **property-based testing** to ensure comprehensive coverage. These approaches are complementary:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs

Together, they provide comprehensive coverage where unit tests catch concrete bugs and property tests verify general correctness.

### Property-Based Testing

**Framework Selection**:
- **JavaScript/TypeScript**: fast-check
- **Python**: Hypothesis
- **General**: Each property test must run minimum 100 iterations

**Property Test Configuration**:
```typescript
// Example using fast-check
import fc from 'fast-check';

// Feature: thinktales-ai, Property 7: Dependency Ordering
test('roadmap respects topic dependencies', () => {
  fc.assert(
    fc.property(
      fc.array(topicWithDependenciesArbitrary()),
      fc.record({
        startDate: fc.date(),
        endDate: fc.date(),
        dailyHours: fc.integer({ min: 1, max: 8 })
      }),
      (topics, constraints) => {
        const roadmap = generateRoadmap(topics, constraints);
        
        // Verify all prerequisites appear before dependent topics
        for (const topic of topics) {
          const topicIndex = findTopicIndex(roadmap, topic.id);
          for (const prereqId of topic.prerequisites) {
            const prereqIndex = findTopicIndex(roadmap, prereqId);
            expect(prereqIndex).toBeLessThan(topicIndex);
          }
        }
      }
    ),
    { numRuns: 100 }
  );
});
```

**Property Test Tags**:
Each property test MUST include a comment referencing the design property:
```typescript
// Feature: thinktales-ai, Property 17: Weak Area Flagging
// For any quiz result with score < 60%, the associated concept SHALL be flagged
```

### Unit Testing

**Focus Areas**:
1. **Specific Examples**: Test known input-output pairs
2. **Edge Cases**: Empty inputs, boundary values, special characters
3. **Error Conditions**: Invalid inputs, missing data, constraint violations
4. **Integration Points**: API contracts, database operations, external service calls

**Unit Test Balance**:
- Avoid writing too many unit tests for scenarios covered by properties
- Focus unit tests on concrete examples and integration points
- Use unit tests for error handling and edge cases

**Example Unit Tests**:
```typescript
describe('Story Generation Service', () => {
  test('generates story for specific concept', async () => {
    const request = {
      conceptName: 'Doppler Effect',
      conceptDescription: 'Change in frequency due to relative motion',
      studentProfile: mockStudentProfile,
      careerGoal: { type: 'ISRO' },
      difficultyLevel: 3
    };
    
    const story = await storyService.generateStory(request);
    
    expect(story.title).toBeDefined();
    expect(story.characters.length).toBeGreaterThan(0);
    expect(story.scenes.length).toBeGreaterThan(0);
  });
  
  test('handles empty concept name', async () => {
    const request = { ...mockRequest, conceptName: '' };
    
    await expect(storyService.generateStory(request))
      .rejects.toThrow('Concept name is required');
  });
});
```

### Integration Testing

**API Integration Tests**:
- Test complete request-response cycles
- Verify authentication and authorization
- Test error responses and status codes
- Validate response schemas

**Database Integration Tests**:
- Test CRUD operations
- Verify transaction rollbacks
- Test concurrent access scenarios
- Validate data integrity constraints

**External Service Integration**:
- Mock LLM API responses for consistent testing
- Test retry logic and timeout handling
- Verify fallback behavior when services unavailable

### End-to-End Testing

**Critical User Flows**:
1. **Onboarding Flow**: Profile creation → Syllabus upload → Roadmap generation
2. **Learning Flow**: View daily plan → Complete activity → Take quiz → View progress
3. **Career Planning Flow**: Set career goal → Upload JD → View skill gaps → Get recommendations
4. **Resume Flow**: Complete concepts → Complete projects → View updated resume → Export PDF

**E2E Test Tools**:
- **Web**: Playwright or Cypress
- **Mobile**: Detox (React Native) or Flutter Driver

### Performance Testing

**Load Testing**:
- Simulate 1000 concurrent users
- Test roadmap generation under load
- Verify database query performance
- Test API response times

**Stress Testing**:
- Test with large syllabi (100+ topics)
- Test with extensive progress history (1000+ events)
- Test PDF generation for complex roadmaps

**Performance Targets**:
- API response time: < 500ms (p95)
- Roadmap generation: < 5 seconds
- PDF generation: < 10 seconds
- Story generation: < 15 seconds

### Test Data Management

**Test Data Generators**:
- Create realistic student profiles
- Generate sample syllabi with various structures
- Create mock progress data
- Generate sample job descriptions

**Data Anonymization**:
- Use synthetic data for testing
- Anonymize any production data used in testing
- Never use real student PII in tests

### Continuous Integration

**CI Pipeline**:
1. Run linting and code formatting checks
2. Run unit tests (must pass 100%)
3. Run property tests (must pass 100%)
4. Run integration tests
5. Generate code coverage report (target: >80%)
6. Run security scans
7. Build and deploy to staging

**Test Coverage Requirements**:
- Overall coverage: >80%
- Critical paths (roadmap generation, progress tracking): >90%
- Error handling: >85%

### Testing Checklist

**Before Each Release**:
- [ ] All unit tests passing
- [ ] All property tests passing (100 iterations each)
- [ ] Integration tests passing
- [ ] E2E tests for critical flows passing
- [ ] Performance tests meeting targets
- [ ] Security scan completed with no critical issues
- [ ] Code coverage meets requirements
- [ ] Manual testing of new features completed
- [ ] Accessibility testing completed
- [ ] Mobile responsiveness verified

## Implementation Notes

### Development Phases

**Phase 1: Core Infrastructure (Weeks 1-2)**
- Set up project structure and development environment
- Implement authentication and profile management
- Set up databases (PostgreSQL, MongoDB, Redis)
- Create API gateway and basic routing

**Phase 2: Syllabus and Roadmap (Weeks 3-4)**
- Implement syllabus parser
- Build roadmap generation algorithm
- Create daily plan generator
- Implement offline storage

**Phase 3: Story Generation (Week 5)**
- Integrate LLM API
- Implement story generation service
- Create story caching mechanism
- Build visual outline generator

**Phase 4: Progress and Career (Weeks 6-7)**
- Implement progress tracking
- Build career mapping service
- Create skill gap analyzer
- Implement adaptive roadmap adjustments

**Phase 5: Resume and Export (Week 8)**
- Build living resume service
- Implement PDF generation
- Create resume update automation
- Build export functionality

**Phase 6: Polish and Testing (Weeks 9-10)**
- Comprehensive testing (unit, property, integration, E2E)
- Performance optimization
- Mobile responsiveness refinement
- User feedback incorporation

### Security Considerations

**Authentication**:
- Use JWT tokens with short expiration (15 minutes)
- Implement refresh token rotation
- Enforce strong password requirements
- Add rate limiting on auth endpoints

**Data Protection**:
- Encrypt sensitive data at rest (AES-256)
- Use HTTPS for all communications
- Implement CORS policies
- Sanitize all user inputs to prevent injection attacks

**Privacy**:
- Comply with data protection regulations (GDPR, etc.)
- Provide data export and deletion capabilities
- Anonymize analytics data
- Clear privacy policy and terms of service

### Scalability Considerations

**Horizontal Scaling**:
- Stateless API services for easy scaling
- Load balancer for traffic distribution
- Database read replicas for read-heavy operations
- Caching layer (Redis) to reduce database load

**Async Processing**:
- Queue system for long-running tasks (story generation, PDF creation)
- Background workers for roadmap adjustments
- Batch processing for analytics and metrics

**Data Partitioning**:
- Partition user data by user ID
- Separate hot and cold data
- Archive old progress data after 1 year

### Monitoring and Observability

**Application Metrics**:
- Request rate, error rate, response time
- Active users, daily active users
- Feature usage statistics
- Roadmap completion rates

**Business Metrics**:
- User retention rate
- Average daily task completion
- Skill improvement rates
- User satisfaction scores

**Logging**:
- Structured logging with correlation IDs
- Log aggregation and search (ELK stack or similar)
- Error tracking (Sentry or similar)
- Performance monitoring (New Relic or similar)

## Conclusion

This design document provides a comprehensive blueprint for implementing ThinkTales AI. The architecture is designed to be scalable, maintainable, and user-centric, with strong emphasis on AI-driven personalization, offline functionality, and explainable recommendations.

The modular design allows for independent development and testing of each component, while the well-defined interfaces ensure smooth integration. The dual testing approach (unit + property-based) ensures both specific correctness and general system properties are validated.

Key success factors:
1. **Quality AI Integration**: Effective LLM prompting for story generation and content creation
2. **Robust Offline Support**: Seamless offline-online synchronization
3. **Adaptive Intelligence**: Roadmap adjustments based on real progress data
4. **User Trust**: Explainable AI decisions and transparent reasoning
5. **Performance**: Fast response times and efficient resource usage

The implementation should proceed in phases, with continuous testing and user feedback incorporation to ensure the final product meets the needs of students and achieves the core philosophy: "Stories that teach. Plans that succeed."
