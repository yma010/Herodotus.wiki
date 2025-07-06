<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Teacher Marketplace Database Schema Documentation</h1>
<h2>📊 <strong>Overview</strong></h2>
<p>This document describes the complete database schema for the Teacher Marketplace application built with Supabase PostgreSQL. The schema supports user authentication, teacher profiles, student bookings, payments, messaging, and file storage.</p>
<p><strong>Project ID:</strong> 
<strong>Database:</strong> PostgreSQL (Supabase)<br>
<strong>Version:</strong> Initial Schema v1.0</p>
<hr>
<h2>🏗️ <strong>Architecture Overview</strong></h2>
<pre><code>┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   auth.users    │────│    profiles     │────│ student_profiles│
│  (Supabase)     │    │   (extends)     │    │    teacher_     │
└─────────────────┘    └─────────────────┘    │   profiles      │
                              │                └─────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │                   │
            ┌───────▼───────┐   ┌───────▼───────┐
            │   bookings    │   │   messages    │
            └───────┬───────┘   └───────────────┘
                    │
        ┌───────────┼───────────┐
        │           │           │
   ┌────▼────┐ ┌───▼───┐ ┌─────▼─────┐
   │payments │ │reviews│ │ teaching_ │
   │         │ │       │ │ materials │
   └─────────┘ └───────┘ └───────────┘
</code></pre>
<hr>
<h2>📋 <strong>Tables Reference</strong></h2>
<h3>🗂️ <strong>1. Core Tables</strong></h3>

Table | Purpose | Relationships
-- | -- | --
profiles | Extends Supabase auth.users with app-specific data | → student_profiles, teacher_profiles
student_profiles | Student-specific profile information | profiles ←
teacher_profiles | Teacher-specific profile and qualifications | profiles ←
bookings | Lesson bookings between students and teachers | profiles, teacher_profiles ←
payments | Payment records linked to bookings | bookings ←
reviews | Student reviews for completed lessons | bookings, teacher_profiles ←
messages | Direct messaging between users | profiles ←
teaching_materials | Files uploaded by teachers | teacher_profiles ←


<hr>
<h2>📚 <strong>Additional Notes</strong></h2>
<h3><strong>Data Types Used</strong></h3>
<ul>
<li><code>UUID</code>: Primary keys and foreign keys</li>
<li><code>TEXT</code>: Variable length strings</li>
<li><code>TEXT[]</code>: Arrays for multi-select data</li>
<li><code>JSONB</code>: Structured data (availability schedules)</li>
<li><code>DECIMAL(10,2)</code>: Monetary values</li>
<li><code>TIMESTAMP WITH TIME ZONE</code>: All timestamps</li>
<li><code>BOOLEAN</code>: True/false flags</li>
</ul>
<h3><strong>Naming Conventions</strong></h3>
<ul>
<li>Tables: <code>snake_case</code>, plural nouns</li>
<li>Columns: <code>snake_case</code></li>
<li>Foreign keys: <code>table_name_id</code></li>
<li>Indexes: <code>idx_table_column</code></li>
<li>Policies: Descriptive names in quotes</li>
</ul>
<h3><strong>Performance Considerations</strong></h3>
<ul>
<li>GIN indexes for array columns (subjects search)</li>
<li>Composite indexes for common query patterns</li>
<li>Proper foreign key relationships for data integrity</li>
<li>RLS policies optimized for common access patterns</li>
</ul>
<h3><strong>Future Enhancements</strong></h3>
<ul>
<li>Add full-text search for teacher bios</li>
<li>Implement soft deletes for important records</li>
<li>Add audit trails for sensitive operations</li>
<li>Consider partitioning for large message tables</li>
</ul></body></html><!--EndFragment-->
</body>
</html>