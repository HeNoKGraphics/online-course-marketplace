# Class Diagram

## User
- id
- name
- email
- password
- role

## Course
- id
- title
- description
- instructorId
- price

## Lesson
- id
- title
- videoUrl
- courseId

## Enrollment
- id
- studentId
- courseId

## Payment
- id
- studentId
- amount
- status