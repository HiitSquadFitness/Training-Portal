# Supabase Setup

1. Create project and copy keys into `.env.local`.
2. Run `sql/schema.sql` in the SQL Editor.
3. In **Authentication -> Providers**, enable **Email**.
4. Optional: Add **GitHub** or **Google** sign-in.
5. Create your first user:
   - Sign-in from `/login` with your email to receive a magic link.
6. Promote a user to **trainer**:
   - In the SQL Editor:
```sql
update profiles set role = 'trainer' where id = '<auth_user_uuid>';
insert into trainers (id, business_name) values ('<auth_user_uuid>', 'Hiit Squad Fitness');
```
