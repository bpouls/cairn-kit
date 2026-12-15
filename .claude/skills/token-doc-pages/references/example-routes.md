# Example file tree (fictional)

A service company — "Irongate Services" — sends proposals to customers. The
customer opens a link, reviews the proposal, and accepts or declines.

```
src/app/
  proposal/
    [token]/
      page.tsx                  — server component, renders proposal
      opengraph-image.tsx       — dynamic OG for link previews
      RespondButtons.tsx        — "Accept" / "Decline" client component
      PrintButton.tsx           — triggers window.print()
  api/
    proposal/
      [token]/
        respond/
          route.ts              — POST: accept or decline
  (print)/
    layout.tsx                  — no nav, clean margins for print
    proposal/[token]/print/
      page.tsx                  — print view
  lib/
    supabase.ts                 — lazy per-request client
    types.ts                    — Proposal, ProposalStatus types
```

---

## Proposal type

```ts
// src/lib/types.ts
export type ProposalStatus = "draft" | "sent" | "accepted" | "declined";

export type Proposal = {
  id: string;             // internal — never in URLs
  token: string;          // UUID — goes in the customer URL
  status: ProposalStatus;
  customer_name: string;
  customer_email: string;
  project_name: string;
  total: number;
  line_items: LineItem[];
  notes: string | null;
  responded_at: string | null;
  created_at: string;
};
```

---

## Page component (abbreviated)

```tsx
// src/app/proposal/[token]/page.tsx
import { notFound } from "next/navigation";
import { getSupabase } from "@/lib/supabase";
import type { Proposal } from "@/lib/types";
import RespondButtons from "./RespondButtons";

export default async function ProposalPage({
  params,
}: {
  params: Promise<{ token: string }>;
}) {
  const { token } = await params;
  const { data, error } = await getSupabase()
    .from("proposals")
    .select("*")
    .eq("token", token)
    .single();

  if (error || !data) return notFound();
  const proposal = data as Proposal;
  const responded = proposal.status === "accepted" || proposal.status === "declined";

  return (
    <div className="min-h-screen bg-gray-50">
      {/* Status banner */}
      {responded && (
        <div className={`border px-5 py-4 text-sm print:hidden ${
          proposal.status === "accepted"
            ? "bg-green-50 border-green-200 text-green-800"
            : "bg-red-50 border-red-200 text-red-800"
        }`}>
          {proposal.status === "accepted"
            ? "✓ Accepted. We'll be in touch shortly."
            : "Declined. Contact us to discuss further."}
        </div>
      )}

      {/* Document content */}
      <main className="max-w-2xl mx-auto px-6 py-10">
        <h1 className="text-2xl font-bold">{proposal.project_name}</h1>
        <p className="text-gray-500">Prepared for {proposal.customer_name}</p>

        {/* Line items... */}

        {/* Accept / Decline — hidden once responded */}
        {!responded && <RespondButtons token={token} />}
      </main>
    </div>
  );
}
```

---

## Respond endpoint

```ts
// src/app/api/proposal/[token]/respond/route.ts
import { NextRequest, NextResponse } from "next/server";
import { getSupabase } from "@/lib/supabase";

export async function POST(
  req: NextRequest,
  { params }: { params: Promise<{ token: string }> }
) {
  const { token } = await params;
  const { response } = await req.json();

  if (response !== "accepted" && response !== "declined") {
    return NextResponse.json({ error: "Invalid response" }, { status: 400 });
  }

  const { data: proposal } = await getSupabase()
    .from("proposals")
    .select("status")
    .eq("token", token)
    .single();

  if (!proposal) {
    return NextResponse.json({ error: "Not found" }, { status: 404 });
  }

  // State guard — 409 if already responded or not yet sent
  if (proposal.status !== "sent") {
    return NextResponse.json(
      { error: "Not in a respondable state" },
      { status: 409 }
    );
  }

  await getSupabase()
    .from("proposals")
    .update({ status: response, responded_at: new Date().toISOString() })
    .eq("token", token);

  return NextResponse.json({ ok: true });
}
```

---

## RespondButtons (client component)

```tsx
// src/app/proposal/[token]/RespondButtons.tsx
"use client";
import { useState } from "react";

export default function RespondButtons({ token }: { token: string }) {
  const [pending, setPending] = useState<"accepted" | "declined" | null>(null);

  async function respond(response: "accepted" | "declined") {
    setPending(response);
    await fetch(`/api/proposal/${token}/respond`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ response }),
    });
    // Reload to show status banner
    window.location.reload();
  }

  return (
    <div className="flex gap-3 mt-6">
      <button
        onClick={() => respond("accepted")}
        disabled={pending !== null}
        className="px-6 py-3 bg-green-700 text-white font-semibold disabled:opacity-50"
      >
        {pending === "accepted" ? "Accepting..." : "Accept"}
      </button>
      <button
        onClick={() => respond("declined")}
        disabled={pending !== null}
        className="px-6 py-3 border border-gray-300 text-gray-700 disabled:opacity-50"
      >
        {pending === "declined" ? "Declining..." : "Decline"}
      </button>
    </div>
  );
}
```
