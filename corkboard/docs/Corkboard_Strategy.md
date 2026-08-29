# Corkboard — A Campus Gig & Skills Marketplace
### "Pin it. Earn it. Trust it."

A working proof-of-concept and strategy for turning the informal, word-of-mouth campus economy (WhatsApp groups, hostel notice boards, Instagram stories) into one trusted, searchable, and rewarding platform.

Open `prototype/index.html` in any browser to see the interactive concept — no build tools needed.

---

## 1. The Idea in One Line

Every campus is already a bulletin board covered in scribbled index cards: "Need a poster by tonight," "Teaching guitar, ₹300/hr," "Guy with a camera wanted for fest." Corkboard just makes that bulletin board **digital, searchable, and safe to pin your reputation to.**

Rather than dress this up as another generic "gig app," the entire product borrows its visual and structural language from the objects students already trust on campus: the **notice board**, the **student ID card**, the **library due-date stamp**, and the **class schedule**. Familiar objects lower the trust barrier — a "Verified" rubber stamp reads as more credible to a nineteen-year-old than a blue checkmark ever will.

---

## 2. Answering the Five Questions

### Q1. How can students easily discover opportunities on campus?

- **The Board (home feed):** a corkboard-style feed of pinned gig cards, filterable by category tags (Design, Tutoring, Delivery, Events, Tech, Photography, Errands, Music) that mirror how students already mentally file requests.
- **Proximity-first surfacing:** gigs are tagged by hostel block / department / library / campus zone, so "grocery run, Block C" surfaces first to people who live in Block C — location matters more on a campus than in a city.
- **Time-decay urgency stamps:** cards visually "yellow" and get a `DUE TONIGHT` stamp as their deadline nears, the same way a real notice board's freshest paper stands out.
- **Smart Match notifications:** if a student's profile lists Photoshop + photography, they get pushed new design/photo gigs before they even open the app (see Bonus Ideas → AI recommendations).
- **Class-schedule-aware search:** students can filter gigs by "fits between my 2–4pm free block" using their timetable — a purely campus-native filter no city gig app could offer.

### Q2. How can trust be built between people who have never met?

Trust is the actual product being sold — the marketplace part is just the delivery mechanism. Corkboard builds it in layers, like a passport collecting stamps:

| Layer | Mechanism |
|---|---|
| **Identity** | Sign-up requires college email + student ID upload, verified once by the campus admin/ambassador. No anonymous accounts. |
| **Financial accountability** | Payments are escrowed in-app (see Business Model) and released only on mutual confirmation — no one can vanish with the money or the work. |
| **Behavioral proof** | Every completed gig produces a two-sided rating (requester rates provider *and* provider rates requester — flaky clients get flagged too). |
| **Earned stamps** | Rubber-stamp badges (ID Verified, Payment Verified, Top Rated, Fast Responder, Repeat Client, Dean's Circle) are visually inked onto a student's profile — irreversible, timestamped, non-transferable. |
| **Social proof** | Mutual-friend and mutual-club overlays ("3 people from your hostel have hired Aarav") reduce stranger-danger the way it's reduced in real campus life. |
| **Dispute safety net** | A lightweight campus-ambassador-mediated dispute flow with evidence upload (chat log, photos of delivered work) before any escrow release is contested. |

### Q3. How can students showcase their skills and past work?

Every student gets a **Campus ID Card** profile — a literal digital replica of the ID card in their pocket, because it's a format every student already understands and trusts:

- Front: photo, name, "major," skill tags, hourly/gig rate, availability calendar.
- Back: a **stamp strip** of earned trust badges, a portfolio "photo strip" (before/after design work, event photos, tutoring testimonials), and a scrollable log of completed gigs with star ratings.
- A **"currently open to"** status toggle (Open for gigs / Busy this week / Not taking gigs) — mirrors an away-message, keeps the profile feeling alive rather than static.

### Q4. What incentives keep users active and engaged?

- **Streaks & levels**, framed as *academic* progress, not generic gamification: students move from **Fresher → Regular → Senior → Dean's Circle** as they complete gigs, unlocking lower platform fees and priority placement on the Board.
- **Weekly "Board Drop"** — a Sunday-night push of the week's freshest gigs, timed to when students plan their week, building a habit loop like checking a mess menu.
- **Streak stamps** for consistency (e.g., "3 weeks straight — Reliable Ink" stamp), which double as trust signals for future clients.
- **Campus leaderboard ("Dean's List of Hustle")** — top earners and top-rated helpers per department, refreshed weekly, feeding healthy competition.
- **Referral stamps** — inviting a friend who completes their first gig earns both a physical-feeling "Recruiter" stamp and a fee discount.
- **Micro-rewards redeemable at real campus spots** — canteen/café/print-shop partners (see Business Model) turn in-app points into something students can spend before graduation, unlike generic points that expire unused.

### Q5. How could this platform become sustainable as a business?

See the full Business Model section below — short version: a small **success-fee on completed, escrowed gigs**, **subscription tiers for power-earners and student businesses**, and **hyperlocal advertising/partnerships with campus-adjacent shops**, scaled campus-by-campus through a **student ambassador program** rather than paid city-wide marketing.

---

## 3. Product Pillars & What We Built

### 3.1 Student Profiles — "My ID Card"
Skills, availability, rate card, portfolio strip, verified badges, completed-gig history, mutual connections. Designed to be filled out in under three minutes at sign-up (low-friction onboarding is the #1 lever for supply-side liquidity in a two-sided marketplace).

### 3.2 Gig Marketplace — "The Board"
Post a task or offer a service in one form (styled as filling out an index card). Two symmetrical flows:
- **"I need help"** → post a gig, review applicants, hire, escrow payment, mark complete, rate.
- **"I can help"** → browse/filter the board, apply or instant-book (for standardized services like tutoring slots), get hired, get paid, get rated.

### 3.3 Trust System — "Stamps"
Verification and reputation rendered as literal ink stamps (see prototype's Trust tab) — visually distinct, hard to fake, satisfying to earn. Two-sided reviews. Escrowed payments. Ambassador-mediated disputes.

### 3.4 Campus Insights — "Campus Pulse"
A live dashboard (visible to all students, like a public noticeboard of platform health) showing: trending gig categories this week, top-rated helpers, total ₹ paid out to students this semester, busiest campus zones, and average time-to-hire. This is also the platform's best organic marketing surface — "₹4.2L earned by students this semester" is a headline that sells itself to new users and to college administration.

### 3.5 Business Model — see below.

---

## 4. Business Model

**Attracting users (both sides of the marketplace):**
- Seed each campus by first onboarding a small cohort of **existing informal service-providers** — the guy who already fixes laptops, the girl who already tutors calculus — because supply attracts demand.
- **Campus Ambassador Program:** 5–10 paid/incentivized student reps per college handle sign-up verification, dispute mediation, and grassroots marketing (posters, orientation-week booths, hostel WhatsApp seeding) — cheaper and more credible than any ad spend.
- Free to join, free to post, free to browse — friction only appears at the moment value is created (a completed transaction).

**Revenue streams:**
1. **Success fee on escrowed gigs** — a small percentage (e.g. 6–8%, lower than food-delivery-style cuts because campus trust reduces acquisition cost) taken only when a gig is paid out. No transaction, no fee — this keeps the platform free to try.
2. **Pro tier for power users** ("Dean's Circle Pro") — lower fees, priority Board placement, advanced portfolio/analytics, for students running real micro-businesses (photographers, tutors with recurring students, resellers).
3. **Local business partnerships** — campus-adjacent print shops, cafés, stationery stores, and gyms pay for featured placement in Campus Pulse and sponsor the redemption rewards catalog (a print shop wants foot traffic from students who just got paid).
4. **Institutional/B2B layer** — colleges and student unions pay a flat licensing fee for a white-labeled instance with admin dashboards (useful for placement cells wanting to see which students are building real-world portfolios, and for flagging safety/dispute activity).
5. **(Later) Payments float & fintech layer** — once escrow volume is meaningful, interest on pooled float and premium instant-payout fees become a natural extension.

**Scaling across campuses:**
- Playbook, not headcount: each new campus launch is templated (ambassador recruitment kit, orientation-week launch plan, seed-supply outreach script) so growth is repeatable without rebuilding the product.
- Network effects are **local, not global** — a Delhi University student never needs to see a Bangalore gig, so campuses can be launched and made "feel alive" independently, then cross-pollinated later for city-wide events (fests, inter-college gigs) as a growth lever.
- Data compounds: Campus Pulse gets more valuable (and more sellable to college admin and local businesses) the longer a campus has been live, creating switching costs against copycats.

---

## 5. Bonus Ideas — How They're Woven In

- **AI-powered recommendations:** "Smart Match" pushes gigs to students based on skill tags, past completed categories, and free-time windows pulled from their class schedule.
- **Loyalty & rewards:** streak stamps, level progression (Fresher → Dean's Circle), points redeemable at partner cafés/print shops.
- **Campus ambassador program:** core to both trust (verification) and growth (grassroots launch), detailed above.
- **Referral system:** "Recruiter" stamp + fee discount for successful referrals.
- **Student communities:** category-based "boards within the board" (e.g. a Design Guild, a Tutors' Circle) where members share tips, showcase work, and get first look at relevant gigs.
- **Local business partnerships:** reward redemption + sponsored Campus Pulse placement, detailed above.
- **Gamification & achievement badges:** the entire stamp system doubles as both trust signal and game mechanic — same object, two jobs, by design.
- **Smart search and matching:** category filters, proximity/zone tags, free-time-window filters, and Smart Match notifications.

---

## 6. Why This Design, Not a Generic Dashboard

Most gig-app concepts default to a left sidebar, a hero with a big number and a gradient, and a blue "trust badge." That reads as a fintech SaaS product, not something built for the actual texture of campus life. Corkboard instead borrows its structure from three objects every student already trusts and understands — **the notice board, the ID card, and the ink stamp** — so the interface teaches itself. Verification looks like a stamp because stamps already mean "official" to every student who has queued at a registrar's office. A profile looks like an ID card because that's the actual object of trust already in their pocket. Nothing in the interface needs to be explained; it's already fluent in campus vernacular.
