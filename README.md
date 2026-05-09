# Testify: Intelligent Test Creation and Assessment Platform

Testify helps educators, trainers, and learning teams create, manage, and deliver tests from one web application. It supports manual test creation, AI-assisted question generation from learning materials, knowledge-based chat, and speech-to-text processing for media-based content.

## What Testify Does

Testify gives teams a single place to prepare and run assessments. Users can browse available tests, take tests online, review their own activity, and manage tests they created.

The platform can also turn source materials into assessment content. Text documents can be processed into structured learning chunks, used for knowledge search, and converted into multiple-choice questions. Audio or video content can be transcribed so spoken material can become part of the learning workflow.

## Who It Is For

- Schools and universities that need a flexible test platform
- Teachers who want to create tests faster from existing materials
- Training teams that work with documents, lessons, recordings, or video content
- Organizations that want a foundation for AI-assisted learning and assessment workflows

## Main Capabilities

- User accounts and authenticated access
- Public and private tests
- Manual test and question creation
- Online test taking
- Test ownership and editing
- Test history and user activity tracking
- AI-assisted question generation from educational content
- Knowledge chat over uploaded or indexed material
- Speech-to-text processing for audio and video sources
- Kubernetes-ready deployment for production environments

## How Clients Use It

### 1. Sign in

Users open the Testify web application and sign in with their account.

### 2. Browse or create tests

Students can browse tests available to them. Teachers and test owners can create new tests manually or prepare tests from uploaded learning materials.

### 3. Take assessments

Students answer questions in the browser. Testify tracks the session and records test activity.

### 4. Generate content from materials

Learning materials can be processed into chunks, used for knowledge search, or converted into generated questions. This helps teams reuse existing documents and lessons instead of writing every question from scratch.

### 5. Work with media

Audio and video sources can be sent through speech-to-text processing. Transcribed content can then support learning, search, and assessment workflows.

## Platform Overview

Testify is built as a set of focused services:

- Web application for the user experience
- Core product API for users, tests, sessions, and permissions
- Content processing service for uploaded text
- Assessment generation service for AI-created questions
- Knowledge service for retrieval and chat workflows
- Speech service for audio and video transcription
- Credential service for secure internal API key management

This structure lets the platform scale different workloads independently, such as web traffic, test management, AI generation, and speech processing.

## Deployment

Testify is designed for Kubernetes-based deployment. In production, each major product capability runs in its own service area so the system can be monitored, scaled, and updated independently.

Client access is through the Testify web application. Internal services communicate with each other behind the platform boundary.

## Data and Access

Testify supports both public and private tests. Private tests can be restricted to specific users. User activity, owned tests, test attempts, questions, and generated content are stored in the platform database.

API keys used for AI-backed workflows are managed internally and are not exposed to end users.

## License

Proprietary software. All rights reserved.

You may not copy, redistribute, sublicense, sell, publish, or reuse this project or any part of it without explicit written permission from the owner.
