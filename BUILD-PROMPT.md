# Jeeva dashboard: build prompt for Claude Code

1. Put this file and index.html in one empty folder on your Mac.
2. Open Claude Code in that folder.
3. Paste everything below the line.

---

Read index.html in this folder first. It is a working version of my dashboard, called "Jeeva". BlendX Automations is a project inside it, not the app name. Show "Jeeva" at the top of the sidebar and as the app name. Turn it into a proper app, keeping every feature, the same calculations and the same look unless I say otherwise.

**About me**
I run BlendX Automations in India. We sell protein shake vending machines and also place them at sites such as gyms. I have no coding background, my hours are irregular, and I use a phone and a Mac. Explain in simple words and tell me exactly what to click whenever I must do something.

**What it must do for me**
Tell me each day: what to do, who to follow up, who owes me money, which machine needs me, and how much profit I really made.

**Build it with**
- React, TypeScript, Vite, Tailwind.
- Supabase for sign-in and storage, with row level security so only I can see my data.
- Installable on phone and Mac (PWA).
- Keys only in .env, never in the code or in git.

**Look (original design, do not copy any paid template)**
- Frosted-glass panels over a calm drawn landscape of misty hills. A light look (default) and a dark look, with a switch.
- Figtree font. Deep teal for main actions; rust only for overdue, overspent or broken.
- Graph colours: earned, spent, profit = #00897b, #cf5228, #3a6fd8 in light and #22a89a, #e5714c, #5b93e6 in dark.
- Sidebar on Mac, swipeable tab bar on phone. Buttons at least 44px. Text always easy to read on the glass.
- Small, quick motion: bars grow when a page opens, ticks fill in. None if the device asks for reduced motion.

**Pages**
1. Projects: card per project with client, progress, deadline, next task, profit and health (On track, Due soon, Behind, Late), plus a timeline. Inside: task board (To do, Doing, Waiting, Done) with drag and drop, who does each task, budget against spending, notes, Duplicate with dates moved. A project can hold sub-projects (one level): the main card lists them, and its progress, health and profit include them. My main project is BlendX Automations, with each client order as a sub-project.
2. Today: clock, needs-attention list, the day in time order, today's tasks, a separate list of tasks left from earlier days, follow-ups, payments to collect, bills due, habits, focus timer.
3. Plan: Day and Week as an hour-by-hour grid with coloured blocks and a line for now; Month as a calendar. Tap an empty hour to plan it. Overlapping blocks sit side by side. Shows events, tasks, follow-ups, project deadlines, refills, bills and my Google Calendar (read only).
4. Habits: daily ticks, habits counted several times a day, two-week grid, streaks.
5. Sales: board with New, Contacted, Demo, Quote sent, Won, Lost; value, WhatsApp link, next follow-up. A won deal can record income and start a project.
5b. Quotes: make a quotation from a lead in the same design as index.html, with automatic numbers, 7-day validity, optional offer and transport, amount in words, and a PDF download. Turn an accepted quotation into a GST tax invoice (own number series, HSN, place of supply, CGST+SGST in my state or IGST outside it) and add its balance to payments to collect. An invoice always shows the full agreed price. Invoices are cancelled, never deleted.
6. Machines: name, place, status (Running, Needs repair, Installing, On the way, Ordered, In stock, Sold), placed by us or sold, next refill, next service, earnings and profit per machine, a Refilled button that sets the next date. Stock list with low-stock warning.
7. Money: Business and Personal kept separate. Accounts with live balances, income, expenses, transfers, payments to collect, bills with a Paid button, budgets per category, CSV export for my accountant.
8. Growth: earned, spent and profit graph for 6 or 12 months, monthly profit target gauge, deals by stage, likely income, win rate.
9. Tasks: all tasks with search, priority and repeats.

**Money rules**
- Account balances use the full amount paid or received.
- Business earnings, expenses and profit leave GST out. GST inside an amount = amount x rate / (100 + rate).
- GST card: collected on sales, paid on purchases, and the difference to keep aside, for this month and last month. Label it an estimate that my accountant must confirm. Do not hard-code GST rates; I type the percentage.
- Personal entries never count in business profit or GST. Transfers are never income or expense.
- Indian rupee format. Never store bank account numbers, card numbers, PINs or passwords.

**Quick add bar on every page**
- "Call Ravi tomorrow 5pm" makes a task
- "meeting with vendor monday 10:30am" makes an event
- "project Iron House install by friday" makes a project
- "buy cable tomorrow #iron" adds a task to that project
- "lead Star Gym friday" makes a lead
- "collect 5000 from Ravi friday" makes a payment to collect
- "spent 500 petrol", "got 20000 from Arun", "spent 800 personal groceries" make money entries

**Voice**
- A mic button in the top bar turns speech into text, in the phone app too.

**AI**
- An Ask AI button answers from my data and can add entries when I ask. Call the Claude API only from the server. Never send phone numbers.
- It must ask me before messaging a customer, deleting anything or moving money.

**Alerts**
- Push alerts for timed tasks and events, and one morning summary: today's plan, follow-ups, payments to collect, bills, refills, low stock, late projects, profit this month.

**How to work**
- First show me a short plan and wait for my yes. Then build one page at a time, run it, and let me check it.
- Every delete, tick and payment has Undo. Empty pages say what to do next.
- Write tests for dates, repeats, balances, GST, business/personal separation and streaks.
- Use made-up examples until I give you my real numbers, and mark them as examples.
