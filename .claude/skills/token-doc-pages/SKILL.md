---
name: token-doc-pages
description: >-
  Pattern for public, auth-free document pages in Next.js App Router — quotes,
  proposals, invoices, or any document a business sends to a customer via a
  unique link. Covers token lookup, respond endpoint with state guard, dynamic
  OG image, and print layout. Use when building a shareable document page a
  customer can open, respond to, or pay without logging in.
---

# Token-Based Shareable Document Pages

A pattern for public document pages — quotes, proposals, invoices — where the
customer opens a unique link, reviews the document, and takes an action
(accept, decline, pay) without an account.

## When to use this

Any time a business needs to send a customer a link to a specific document:
- Quote / proposal acceptance
- Invoice payment
- Contract review
- Order confirmation

The customer gets a URL like `yourdomain.com/quote/abc123`. That token is the
only credential required.

---

## Route structure

```
src/app/
  quote/
    [token]/
      page.tsx              — server component: fetch by token, render doc
      opengraph-image.tsx   — dynamic OG image for link previews
      RespondButtons.tsx    — client component for accept/decline buttons
      PrintButton.tsx       — client component ("window.print()")
  api/
    quote/
      [token]/
        respond/
          route.ts          — POST: validate token, guard state, update DB
  (print)/
    layout.tsx              — minimal layout for clean print rendering
    quote/[token]/print/
      page.tsx              — print-optimized view of the same doc
```

---

## Core patterns

### 1. Token lookup (server component)

```ts
// src/app/quote/[token]/page.tsx
import { notFound } from "next/navigation";
import { getSupabase } from "@/lib/supabase";

export default async function QuotePage({
  params,
}: {
  params: Promise<{ token: string }>;
}) {
  const { token } = await params;
  const { data, error } = await getSupabase()
    .from("quotes")
    .select("*")
    .eq("token", token)
    .single();

  if (error || !data) return notFound();

  // render doc...
}
```

`params` is a `Promise` in Next.js 15 App Router — always `await` it.
`notFound()` returns a 404 — the token is the only access control.

### 2. Supabase client — lazy per-request singleton

```ts
// src/lib/supabase.ts
import { createClient } from "@supabase/supabase-js";
import { cache } from "react";

export const getSupabase = cache(() =>
  createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!   // service role bypasses RLS on doc pages
  )
);
```

`React.cache()` memoizes per request — the client is created once and reused
across `page.tsx`, `generateMetadata`, and `opengraph-image.tsx` in the same
render.

Use the **service role key** here, not the anon key. Doc pages are intentionally
public — the token is the access control, not RLS.

### 3. Dynamic metadata

```ts
export async function generateMetadata({
  params,
}: {
  params: Promise<{ token: string }>;
}): Promise<Metadata> {
  const { token } = await params;
  const { data } = await getSupabase()
    .from("quotes")
    .select("customer_name, project_name, total")
    .eq("token", token)
    .single();

  if (!data) return { title: "Quote" };

  return {
    title: `Quote — ${data.project_name}`,
    description: `Review and respond to your quote for ${data.project_name}.`,
  };
}
```

### 4. Dynamic OG image

```ts
// src/app/quote/[token]/opengraph-image.tsx
import { ImageResponse } from "next/og";
import { getSupabase } from "@/lib/supabase";

export const size = { width: 1200, height: 630 };
export const contentType = "image/png";

export default async function Image({
  params,
}: {
  params: Promise<{ token: string }>;
}) {
  const { token } = await params;
  const { data } = await getSupabase()
    .from("quotes")
    .select("customer_name, project_name")
    .eq("token", token)
    .single();

  return new ImageResponse(
    (
      <div style={{ display: "flex", flexDirection: "column",
                    width: "100%", height: "100%",
                    backgroundColor: "#1a1a1a", padding: "64px 72px" }}>
        <div style={{ fontSize: 56, fontWeight: 800, color: "#fff" }}>
          Quote
        </div>
        {data?.project_name && (
          <div style={{ fontSize: 32, color: "#aaa", marginTop: 16 }}>
            {data.project_name}
          </div>
        )}
      </div>
    ),
    size
  );
}
```

### 5. Respond endpoint — state guard

The critical safety check: reject responses if the document isn't in the
right state. Prevents double-accepts and responses to already-processed docs.

```ts
// src/app/api/quote/[token]/respond/route.ts
export async function POST(
  req: NextRequest,
  { params }: { params: Promise<{ token: string }> }
) {
  const { token } = await params;
  const { response } = await req.json(); // "accepted" | "declined"

  if (response !== "accepted" && response !== "declined") {
    return NextResponse.json({ error: "Invalid response" }, { status: 400 });
  }

  const { data: doc } = await getSupabase()
    .from("quotes")
    .select("*")
    .eq("token", token)
    .single();

  if (!doc) {
    return NextResponse.json({ error: "Not found" }, { status: 404 });
  }

  // State guard — only allow responses when status is "sent"
  if (doc.status !== "sent") {
    return NextResponse.json(
      { error: "Document is not in a respondable state" },
      { status: 409 }
    );
  }

  await getSupabase()
    .from("quotes")
    .update({ status: response, responded_at: new Date().toISOString() })
    .eq("token", token);

  // Notify the business — wrap in try/catch, never let this fail the response
  try {
    await resend.emails.send({ /* ... */ });
  } catch (e) {
    await sendAlert("Response notification failed", String(e));
  }

  return NextResponse.json({ ok: true });
}
```

**State machine:** `draft → sent → accepted | declined`
Only `sent` documents accept responses. Return 409 for any other state.

### 6. Status banner in the page

Show status to returning visitors without blocking the doc view:

```tsx
{(doc.status === "accepted" || doc.status === "declined") && (
  <div className={`border px-5 py-4 mb-6 text-sm font-medium print:hidden ${
    doc.status === "accepted"
      ? "bg-green-50 border-green-200 text-green-800"
      : "bg-red-50 border-red-200 text-red-800"
  }`}>
    {doc.status === "accepted"
      ? "✓ You accepted this. We'll be in touch shortly."
      : "You declined this. Contact us to discuss further."}
  </div>
)}
```

`print:hidden` keeps the banner off printed copies.

---

## Schema requirements

The document table needs at minimum:

```sql
create table quotes (
  id          uuid primary key default gen_random_uuid(),
  token       uuid not null unique default gen_random_uuid(),
  status      text not null default 'draft',  -- draft | sent | accepted | declined
  responded_at timestamptz,
  -- ... your document fields
);
```

`token` is separate from `id` — `id` is internal, `token` is what goes in URLs.
Both are UUIDs; a UUID is unguessable in practice (2^122 possibilities).

---

## Things I got wrong the first time

- **Never put `id` in the URL** — always use `token`. Keeps internal IDs out of customer hands and lets you rotate tokens without changing records.
- **Service role key on doc pages** — the token is the access control; RLS would only add complexity here.
- **State guard before every write** — the respond endpoint must check status before updating. Idempotency bugs (double-clicks, retried requests) are common.
- **Wrap notification emails in try/catch** — a failed email must never return a 500 to the customer who just accepted. Log it, alert internally, return 200.
- **`print:hidden` on interactive elements** — status banners, action buttons, and nav should not appear on printed copies.

---

See `references/example-routes.md` for the full generalized file tree.
