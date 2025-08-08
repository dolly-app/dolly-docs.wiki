# Database Design Document – Dolly

## 1. ERD Overview
Entities:
- Users
- Products
- Orders
- Questions & Answers
- Blog Posts
- Categories

---

## 2. Tables
**Users**: id, email, password_hash, role, profile_data.  
**Products**: id, name, description, price, sku, stock, category_id.  
**Orders**: id, user_id, items, status, total_amount.  
**Q&A**: id, product_id, user_id, question_text, answers[].  
**Blog Posts**: id, author_id, title, content, tags[].  
**Categories**: id, name, type.

---

## 3. Optimization
- Indexes on common search fields.
- 3NF normalization with selective denormalization.
- Partitioning for large datasets.

---

## 4. Backup & Recovery
- Daily automated backups.
- Off-site storage.
