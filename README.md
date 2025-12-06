# ScamXpose Backend

## Database Setup (Supabase)
**Project Name:** ScamXpose
**Region:** Singapore

### Tables
**1. scam_reports**
- `id` (UUID): Unique ID
- `created_at`: Timestamp
- `scam_type`: Text (e.g., Phishing)
- `scammer_detail`: Text (Phone/Email) - **Searchable**
- `description`: Text
- `evidence_url`: Text (Link to storage)
- `status`: Text (Default: PENDING)

### Security Policies
1. **Public Read:** Everyone can search/view reports.
2. **Public Report:** Anonymous users can submit reports.
3. **Moderation:** Only authenticated Admins can update status.

### Storage
- Bucket: `evidence` (Public access for uploads)

### Setup for Frontend
Create a `.env` file with:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
(Ask Fahmy for these keys)
