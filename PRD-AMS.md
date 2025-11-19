# Assignment Management System Enhancement

## Features & Requirements

### 1. Filter & Pagination Persistence

**Description:** Filters and pagination must persist after page reloads.

- All filters must persist after page is reloaded.
- Filters and pagination have to be added to the search query, even if the page is reloaded, the page is reloaded with the filter query.

### 2. Admin & Instructor Only Assign Assignment

**Description:** Only admins and selected instructors can assign assignments:- instructors cannot self-assign.

- Disable instructor self-assignment option.
- Show instructor list based on selected team.
- Allow admin to manage instructor holidays to avoid assignment during leave.
- Admin and selected instructors can assign any assignment to any instructor.
- Instructor cannot assign themselves.
- Assignment cannot be assigned to an instructor during holidays.

### 3. Assignment Status Tracking

**Description:** Track skipped, pending, and recheck assignments.

- Add **Skip button** for instructors to mark a student assignment as skipped (optional if necessary then only instructor will mark as skipped).
- Automatically remove skipped status if the student later submits the assignment.
- Display counts for each instructor: **pending**, **checked**, and **recheck** assignments.

### 4. Deadlines & Penalty Management

**Description:** Track deadlines and allow penalties for missed submissions.

- Capture submission timestamps.
- Flag missed deadlines.
- Provide admin interface to apply penalties.
- System logs missed deadlines.
- Admin can add/remove penalties manually.

### 5. Feedback System

**Description:** Unified feedback options.

- Option for **short video or audio feedback** with text feedback.
- Add option for **prompt-based AI feedback assistance** to suggest personalized responses.

### 6. Sorting of Checked Assignments

**Description:** Automatically sort checked assignments by latest check date/time.

- Implement descending sort by check date/time.
- Ensure sorting persists on reload.
- Most recently checked assignments appear at the top.

### 7. AI-Based Code Quality Check

**Description:** Evaluate assignment submissions using AI.

- Allow admin/instructor to input GitHub repository link.
- AI evaluates code for quality, correctness, and requirement adherence.
- Admin/instructor can provide custom prompts for evaluation.
- Add prompt field to provide instructions to AI (e.g., verify required technologies or functionalities).
- AI generates report with code quality metrics.
- Option to flag missing requirements or errors for the instructor.

---

## Summary

1. Filters and pagination persist on reload.
2. Only admins and selected instructors can assign tasks; instructors cannot self-assign.
3. Skip functionality works with automatic update on late submission.
4. AI-based code check works via GitHub link + custom prompt field.
5. Feedback supports text, video, and audio formats.
6. Checked assignments are automatically sorted by check date/time.
7. Prompt-based AI feedback assistance is available for instructors.
8. Admin can view counts of **pending**, **checked**, and **recheck** assignments per instructor.
