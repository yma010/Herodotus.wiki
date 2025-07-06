# Teacher Marketplace Database Schema Documentation

## 📊 **Overview**

This document describes the complete database schema for the Teacher Marketplace application built with Supabase PostgreSQL. The schema supports user authentication, teacher profiles, student bookings, payments, messaging, and file storage.

**Database:** PostgreSQL (Supabase)  
**Version:** Initial Schema v1.0  

---

## 🏗️ **Architecture Overview**

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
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
```

---

## 📋 **Tables Reference**

### 🗂️ **1. Core Tables**

| Table | Purpose | Relationships |
|-------|---------|---------------|
| `profiles` | Extends Supabase auth.users with app-specific data | → student_profiles, teacher_profiles |
| `student_profiles` | Student-specific profile information | profiles ← |
| `teacher_profiles` | Teacher-specific profile and qualifications | profiles ← |
| `bookings` | Lesson bookings between students and teachers | profiles, teacher_profiles ← |
| `payments` | Payment records linked to bookings | bookings ← |
| `reviews` | Student reviews for completed lessons | bookings, teacher_profiles ← |
| `messages` | Direct messaging between users | profiles ← |
| `teaching_materials` | Files uploaded by teachers | teacher_profiles ← |

---

## 📝 **Detailed Schema**

### 👤 **profiles**
*Extends Supabase auth.users with application-specific data*

```sql
CREATE TABLE profiles (
  id UUID REFERENCES auth.users(id) ON DELETE CASCADE PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  full_name TEXT,
  avatar_url TEXT,
  role user_role DEFAULT 'student',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

| Column | Type | Description | Constraints |
|--------|------|-------------|-------------|
| `id` | UUID | Primary key, references auth.users.id | PK, FK, NOT NULL |
| `email` | TEXT | User's email address | UNIQUE, NOT NULL |
| `full_name` | TEXT | User's display name | |
| `avatar_url` | TEXT | Profile picture URL | |
| `role` | user_role | User role enum | DEFAULT 'student' |
| `created_at` | TIMESTAMPTZ | Record creation time | DEFAULT NOW() |
| `updated_at` | TIMESTAMPTZ | Last update time | DEFAULT NOW() |

**Enums:**
- `user_role`: `'student' | 'teacher' | 'admin'`

**Relationships:**
- 1:1 with `auth.users` (Supabase)
- 1:0..1 with `student_profiles`
- 1:0..1 with `teacher_profiles`
- 1:N with `bookings` (as student or teacher)
- 1:N with `messages` (as sender or receiver)

---

### 🎓 **student_profiles**
*Student-specific profile information and learning preferences*

```sql
CREATE TABLE student_profiles (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE UNIQUE,
  interests TEXT[],
  level TEXT,
  goals TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

| Column | Type | Description | Constraints |
|--------|------|-------------|-------------|
| `id` | UUID | Primary key | PK, DEFAULT uuid_generate_v4() |
| `user_id` | UUID | References profiles.id | FK, UNIQUE, NOT NULL |
| `interests` | TEXT[] | Array of subject interests | |
| `level` | TEXT | Student's current level | |
| `goals` | TEXT | Learning goals and objectives | |
| `created_at` | TIMESTAMPTZ | Record creation time | DEFAULT NOW() |
| `updated_at` | TIMESTAMPTZ | Last update time | DEFAULT NOW() |

**Sample Data:**
```json
{
  "interests": ["mathematics", "physics", "programming"],
  "level": "intermediate",
  "goals": "Prepare for university entrance exams"
}
```

---

### 👨‍🏫 **teacher_profiles**
*Teacher qualifications, specializations, and availability*

```sql
CREATE TABLE teacher_profiles (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE UNIQUE,
  bio TEXT,
  experience INTEGER,
  education TEXT,
  subjects TEXT[],
  levels TEXT[],
  formats TEXT[],
  hourly_rate DECIMAL(10,2),
  is_verified BOOLEAN DEFAULT FALSE,
  is_active BOOLEAN DEFAULT TRUE,
  availability JSONB,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

| Column | Type | Description | Constraints |
|--------|------|-------------|-------------|
| `id` | UUID | Primary key | PK, DEFAULT uuid_generate_v4() |
| `user_id` | UUID | References profiles.id | FK, UNIQUE, NOT NULL |
| `bio` | TEXT | Teacher's biography | |
| `experience` | INTEGER | Years of teaching experience | |
| `education` | TEXT | Educational background | |
| `subjects` | TEXT[] | Subjects taught | |
| `levels` | TEXT[] | Levels taught | |
| `formats` | TEXT[] | Teaching formats supported | |
| `hourly_rate` | DECIMAL(10,2) | Price per hour | |
| `is_verified` | BOOLEAN | Admin verification status | DEFAULT FALSE |
| `is_active` | BOOLEAN | Profile active status | DEFAULT TRUE |
| `availability` | JSONB | Weekly availability schedule | |
| `created_at` | TIMESTAMPTZ | Record creation time | DEFAULT NOW() |
| `updated_at` | TIMESTAMPTZ | Last update time | DEFAULT NOW() |

**Sample Data:**
```json
{
  "subjects": ["mathematics", "calculus", "algebra"],
  "levels": ["beginner", "intermediate", "advanced"],
  "formats": ["online", "in-person"],
  "availability": {
    "monday": {"9:00": "17:00"},
    "tuesday": {"9:00": "17:00"},
    "wednesday": {"off": true},
    "thursday": {"9:00": "17:00"},
    "friday": {"9:00": "17:00"},
    "saturday": {"10:00": "15:00"},
    "sunday": {"off": true}
  }
}
```

---

### 📅 **bookings**
*Lesson bookings between students and teachers*

```sql
CREATE TABLE bookings (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  student_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  teacher_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  teacher_profile_id UUID REFERENCES teacher_profiles(id) ON DELETE CASCADE,
  subject TEXT NOT NULL,
  level TEXT NOT NULL,
  format TEXT NOT NULL,
  duration INTEGER NOT NULL,
  scheduled_at TIMESTAMP WITH TIME ZONE NOT NULL,
  status booking_status DEFAULT 'pending',
  total_amount DECIMAL(10,2) NOT NULL,
  notes TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

| Column | Type | Description | Constraints |
|--------|------|-------------|-------------|
| `id` | UUID | Primary key | PK, DEFAULT uuid_generate_v4() |
| `student_id` | UUID | References profiles.id (student) | FK, NOT NULL |
| `teacher_id` | UUID | References profiles.id (teacher) | FK, NOT NULL |
| `teacher_profile_id` | UUID | References teacher_profiles.id | FK, NOT NULL |
| `subject` | TEXT | Subject being taught | NOT NULL |
| `level` | TEXT | Difficulty level | NOT NULL |
| `format` | TEXT | Lesson format | NOT NULL |
| `duration` | INTEGER | Lesson duration in minutes | NOT NULL |
| `scheduled_at` | TIMESTAMPTZ | Scheduled lesson time | NOT NULL |
| `status` | booking_status | Booking status | DEFAULT 'pending' |
| `total_amount` | DECIMAL(10,2) | Total cost | NOT NULL |
| `notes` | TEXT | Additional notes | |
| `created_at` | TIMESTAMPTZ | Record creation time | DEFAULT NOW() |
| `updated_at` | TIMESTAMPTZ | Last update time | DEFAULT NOW() |

**Enums:**
- `booking_status`: `'pending' | 'confirmed' | 'completed' | 'cancelled'`

**Business Rules:**
- Duration must be between 30-180 minutes
- Scheduled time must be in the future
- Student and teacher cannot be the same person
- Teacher must be available at scheduled time

---

### 💳 **payments**
*Payment records for bookings via Stripe*

```sql
CREATE TABLE payments (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  booking_id UUID REFERENCES bookings(id) ON DELETE CASCADE UNIQUE,
  stripe_payment_intent_id TEXT UNIQUE,
  amount DECIMAL(10,2) NOT NULL,
  status payment_status DEFAULT 'pending',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

| Column | Type | Description | Constraints |
|--------|------|-------------|-------------|
| `id` | UUID | Primary key | PK, DEFAULT uuid_generate_v4() |
| `booking_id` | UUID | References bookings.id | FK, UNIQUE, NOT NULL |
| `stripe_payment_intent_id` | TEXT | Stripe payment intent ID | UNIQUE |
| `amount` | DECIMAL(10,2) | Payment amount | NOT NULL |
| `status` | payment_status | Payment status | DEFAULT 'pending' |
| `created_at` | TIMESTAMPTZ | Record creation time | DEFAULT NOW() |
| `updated_at` | TIMESTAMPTZ | Last update time | DEFAULT NOW() |

**Enums:**
- `payment_status`: `'pending' | 'completed' | 'failed' | 'refunded'`

**Business Rules:**
- One payment per booking (1:1 relationship)
- Amount should match booking.total_amount
- Stripe integration for processing

---

### ⭐ **reviews**
*Student reviews for completed lessons*

```sql
CREATE TABLE reviews (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  booking_id UUID REFERENCES bookings(id) ON DELETE CASCADE UNIQUE,
  teacher_profile_id UUID REFERENCES teacher_profiles(id) ON DELETE CASCADE,
  reviewer_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  rating INTEGER CHECK (rating >= 1 AND rating <= 5),
  comment TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

| Column | Type | Description | Constraints |
|--------|------|-------------|-------------|
| `id` | UUID | Primary key | PK, DEFAULT uuid_generate_v4() |
| `booking_id` | UUID | References bookings.id | FK, UNIQUE, NOT NULL |
| `teacher_profile_id` | UUID | References teacher_profiles.id | FK, NOT NULL |
| `reviewer_id` | UUID | References profiles.id (student) | FK, NOT NULL |
| `rating` | INTEGER | Star rating 1-5 | CHECK (rating >= 1 AND rating <= 5) |
| `comment` | TEXT | Review comment | |
| `created_at` | TIMESTAMPTZ | Record creation time | DEFAULT NOW() |

**Business Rules:**
- One review per booking (1:1 relationship)
- Only students can review teachers
- Reviews can only be created after lesson completion
- Rating must be between 1-5 stars

---

### 💬 **messages**
*Direct messaging between users*

```sql
CREATE TABLE messages (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  sender_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  receiver_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  content TEXT NOT NULL,
  read BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

| Column | Type | Description | Constraints |
|--------|------|-------------|-------------|
| `id` | UUID | Primary key | PK, DEFAULT uuid_generate_v4() |
| `sender_id` | UUID | References profiles.id | FK, NOT NULL |
| `receiver_id` | UUID | References profiles.id | FK, NOT NULL |
| `content` | TEXT | Message content | NOT NULL |
| `read` | BOOLEAN | Read status | DEFAULT FALSE |
| `created_at` | TIMESTAMPTZ | Message timestamp | DEFAULT NOW() |

**Features:**
- Real-time messaging via Supabase subscriptions
- Read status tracking
- Message history preservation

---

### 📁 **teaching_materials**
*Files and resources uploaded by teachers*

```sql
CREATE TABLE teaching_materials (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  teacher_profile_id UUID REFERENCES teacher_profiles(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  description TEXT,
  file_type TEXT NOT NULL,
  file_url TEXT NOT NULL,
  file_size INTEGER,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

| Column | Type | Description | Constraints |
|--------|------|-------------|-------------|
| `id` | UUID | Primary key | PK, DEFAULT uuid_generate_v4() |
| `teacher_profile_id` | UUID | References teacher_profiles.id | FK, NOT NULL |
| `title` | TEXT | Material title | NOT NULL |
| `description` | TEXT | Material description | |
| `file_type` | TEXT | File MIME type | NOT NULL |
| `file_url` | TEXT | Supabase Storage URL | NOT NULL |
| `file_size` | INTEGER | File size in bytes | |
| `created_at` | TIMESTAMPTZ | Upload timestamp | DEFAULT NOW() |

**Supported File Types:**
- Documents: PDF, DOC, DOCX
- Images: JPG, PNG, GIF
- Videos: MP4, MOV, AVI
- Audio: MP3, WAV

---

## 🔐 **Row Level Security (RLS)**

### **Security Model**

All tables have Row Level Security enabled with policies that ensure:

1. **Data Isolation**: Users can only access their own data
2. **Role-based Access**: Different permissions for students, teachers, and admins
3. **Public Data**: Some data is publicly readable (teacher profiles, reviews)

### **Key RLS Policies**

#### **profiles**
```sql
-- Users can view all profiles (public data)
CREATE POLICY "Users can view all profiles" ON profiles
  FOR SELECT USING (true);

-- Users can only update their own profile
CREATE POLICY "Users can update own profile" ON profiles
  FOR UPDATE USING (auth.uid() = id);
```

#### **teacher_profiles**
```sql
-- Anyone can view active teacher profiles
CREATE POLICY "Users can view active teacher profiles" ON teacher_profiles
  FOR SELECT USING (is_active = true);

-- Teachers can manage their own profile
CREATE POLICY "Teachers can manage own profile" ON teacher_profiles
  FOR ALL USING (auth.uid() = user_id);
```

#### **bookings**
```sql
-- Users can only see bookings they're involved in
CREATE POLICY "Users can view own bookings" ON bookings
  FOR SELECT USING (auth.uid() = student_id OR auth.uid() = teacher_id);

-- Students can create bookings
CREATE POLICY "Students can create bookings" ON bookings
  FOR INSERT WITH CHECK (auth.uid() = student_id);
```

#### **messages**
```sql
-- Users can only see messages they sent or received
CREATE POLICY "Users can view own messages" ON messages
  FOR SELECT USING (auth.uid() = sender_id OR auth.uid() = receiver_id);

-- Users can send messages
CREATE POLICY "Users can send messages" ON messages
  FOR INSERT WITH CHECK (auth.uid() = sender_id);
```

---

## 📊 **Indexes**

Performance-critical indexes for common queries:

```sql
-- Booking queries
CREATE INDEX idx_bookings_student_id ON bookings(student_id);
CREATE INDEX idx_bookings_teacher_id ON bookings(teacher_id);
CREATE INDEX idx_bookings_scheduled_at ON bookings(scheduled_at);

-- Message queries
CREATE INDEX idx_messages_sender_receiver ON messages(sender_id, receiver_id);

-- Teacher search
CREATE INDEX idx_teacher_profiles_subjects ON teacher_profiles USING GIN(subjects);

-- Review aggregation
CREATE INDEX idx_reviews_teacher_profile_id ON reviews(teacher_profile_id);
```

---

## 🔄 **Database Functions & Triggers**

### **User Profile Creation**
Automatically creates a profile when a user signs up:

```sql
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO profiles (id, email, full_name, avatar_url)
  VALUES (
    NEW.id,
    NEW.email,
    NEW.raw_user_meta_data->>'full_name',
    NEW.raw_user_meta_data->>'avatar_url'
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION handle_new_user();
```

---

## 📦 **Storage Buckets**

### **Supabase Storage Configuration**

| Bucket | Purpose | Public | Max Size | Allowed Types |
|--------|---------|--------|----------|---------------|
| `avatars` | Profile pictures | ✅ | 5MB | JPG, PNG, GIF |
| `teaching-materials` | Teaching resources | ✅ | 50MB | PDF, DOC, MP4, etc. |

### **Storage Policies**

```sql
-- Users can upload their own avatar
CREATE POLICY "Users can upload own avatar" ON storage.objects
  FOR INSERT WITH CHECK (
    bucket_id = 'avatars' AND 
    auth.uid()::text = (storage.foldername(name))[1]
  );

-- Teachers can upload teaching materials
CREATE POLICY "Teachers can upload materials" ON storage.objects
  FOR INSERT WITH CHECK (
    bucket_id = 'teaching-materials' AND 
    EXISTS (SELECT 1 FROM teacher_profiles WHERE user_id = auth.uid())
  );
```

---

## 🔍 **Common Queries**

### **Find Teachers by Subject**
```sql
SELECT tp.*, p.full_name, p.avatar_url, AVG(r.rating) as avg_rating
FROM teacher_profiles tp
JOIN profiles p ON tp.user_id = p.id
LEFT JOIN reviews r ON r.teacher_profile_id = tp.id
WHERE tp.is_active = true 
  AND 'mathematics' = ANY(tp.subjects)
GROUP BY tp.id, p.full_name, p.avatar_url
ORDER BY avg_rating DESC NULLS LAST;
```

### **Get Student's Upcoming Bookings**
```sql
SELECT b.*, tp.*, p.full_name as teacher_name
FROM bookings b
JOIN teacher_profiles tp ON b.teacher_profile_id = tp.id
JOIN profiles p ON b.teacher_id = p.id
WHERE b.student_id = $1 
  AND b.scheduled_at > NOW()
  AND b.status IN ('confirmed', 'pending')
ORDER BY b.scheduled_at ASC;
```

### **Teacher Dashboard Stats**
```sql
SELECT 
  COUNT(DISTINCT b.student_id) as total_students,
  COUNT(*) as total_lessons,
  SUM(CASE WHEN b.status = 'completed' THEN b.total_amount ELSE 0 END) as total_earnings,
  AVG(r.rating) as avg_rating
FROM bookings b
LEFT JOIN reviews r ON r.booking_id = b.id
WHERE b.teacher_id = $1;
```

---

## 🚀 **Migration History**

| Version | Date | Description |
|---------|------|-------------|
| v1.0 | 2025-01-06 | Initial schema with all core tables |
| v1.1 | 2025-01-06 | Added storage buckets and policies |
| v1.2 | 2025-01-06 | Fixed conflicts and safe migrations |

---

## 📚 **Additional Notes**

### **Data Types Used**
- `UUID`: Primary keys and foreign keys
- `TEXT`: Variable length strings
- `TEXT[]`: Arrays for multi-select data
- `JSONB`: Structured data (availability schedules)
- `DECIMAL(10,2)`: Monetary values
- `TIMESTAMP WITH TIME ZONE`: All timestamps
- `BOOLEAN`: True/false flags

### **Naming Conventions**
- Tables: `snake_case`, plural nouns
- Columns: `snake_case`
- Foreign keys: `table_name_id`
- Indexes: `idx_table_column`
- Policies: Descriptive names in quotes

### **Performance Considerations**
- GIN indexes for array columns (subjects search)
- Composite indexes for common query patterns
- Proper foreign key relationships for data integrity
- RLS policies optimized for common access patterns

### **Future Enhancements**
- Add full-text search for teacher bios
- Implement soft deletes for important records
- Add audit trails for sensitive operations
- Consider partitioning for large message tables