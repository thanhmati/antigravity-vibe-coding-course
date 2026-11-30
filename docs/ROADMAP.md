# 🗺️ Learning Roadmap — Lộ Trình Học

> Bản đồ visual giúp bạn (dù là **Non-Developer** hay **Developer**) hiểu lộ trình học và mối liên hệ giữa các section.

---

## Overview

```mermaid
graph TD
    START(("🎬 Bắt đầu")) --> S0

    S0["🛠️ Section 0: Environment Setup\n━━━━━━━━━━━━━━\n• Antigravity App, Node LTS v24/v26, Git, GitHub\n• Dành cho cả Non-Developer\n• 1 lecture · ~25m"]

    S0 --> S1["🧱 Section 1: Foundation\n━━━━━━━━━━━━━━\n• AI Agent Loop & 4 Surfaces\n• SE vs Knowledge Work · Pricing\n• 5 lectures · ~2h"]

    S1 --> S2["⚙️ Section 2: Core Concepts\n━━━━━━━━━━━━━━\n• Gemini 4, Orchestrator, Sandbox\n• Rules, /learn, Skills & /run-workflow\n• 9 lectures · ~4h"]

    S2 --> S3["✍️ Section 3: Prompt & Harness\n━━━━━━━━━━━━━━\n• Framework 4 phần & /plan /grill-me\n• 3-Layer Verification & Security\n• 4 lectures · ~2h"]

    S3 --> S4["🧠 Section 4: Context Engineering\n━━━━━━━━━━━━━━\n• AGENTS.md, /compact, /btw, /context\n• Knowledge Items & Lazy MCP\n• 10 lectures · ~4-5h"]

    S4 --> S5["🤖 Section 5: Multi-Agent\n━━━━━━━━━━━━━━\n• Subagents, /swarm, /boost, /teamwork\n• Built-in Browser & /automation\n• 6 lectures · ~3-3.5h"]

    S5 --> S6["🔌 Section 6: MCP & Security\n━━━━━━━━━━━━━━\n• MCP/ACP/A2A & /generative_ui\n• Marketplace, MCP Apps, Hooks & GitHub\n• 6 lectures · ~3-3.5h"]

    S6 --> S7["🎨 Section 7: Vibe Coding Projects\n━━━━━━━━━━━━━━\n• Spec-Driven VibeSpace + Supabase\n• Game 3D với /swarm + /browser\n• 11 lectures · ~6-8h"]

    S7 --> FINISH(("🏆 Hoàn thành!"))

    style START fill:#fbbf24,stroke:#f59e0b,color:#000
    style S0 fill:#4285F4,stroke:#1a73e8,color:#fff
    style S1 fill:#3b82f6,stroke:#2563eb,color:#fff
    style S2 fill:#8b5cf6,stroke:#7c3aed,color:#fff
    style S3 fill:#ec4899,stroke:#db2777,color:#fff
    style S4 fill:#f59e0b,stroke:#d97706,color:#000
    style S5 fill:#10b981,stroke:#059669,color:#fff
    style S6 fill:#ef4444,stroke:#dc2626,color:#fff
    style S7 fill:#06b6d4,stroke:#0891b2,color:#fff
    style FINISH fill:#22c55e,stroke:#16a34a,color:#fff
```

---

## Skill Progression

```mermaid
graph LR
    subgraph "🟢 Beginner (Non-Dev & Dev)"
        B1["Hiểu Agent Loop & 4 Surfaces"]
        B2["Setup App + Sandbox an toàn"]
        B3["/generative_ui & Prompt 4 phần"]
    end

    subgraph "🟡 Intermediate"
        I1["Rules, Skills & /run-workflow"]
        I2["Context Docs, /compact & /btw"]
        I3["3-Layer Verification & /learn"]
    end

    subgraph "🔴 Advanced"
        A1["/swarm, /boost, /teamwork"]
        A2["MCP, Hooks & Security"]
        A3["Spec-Driven Production Apps"]
    end

    B1 --> B2 --> B3 --> I1 --> I2 --> I3 --> A1 --> A2 --> A3

    style B1 fill:#dcfce7,stroke:#16a34a,color:#000
    style B2 fill:#dcfce7,stroke:#16a34a,color:#000
    style B3 fill:#dcfce7,stroke:#16a34a,color:#000
    style I1 fill:#fef9c3,stroke:#ca8a04,color:#000
    style I2 fill:#fef9c3,stroke:#ca8a04,color:#000
    style I3 fill:#fef9c3,stroke:#ca8a04,color:#000
    style A1 fill:#fecaca,stroke:#dc2626,color:#000
    style A2 fill:#fecaca,stroke:#dc2626,color:#000
    style A3 fill:#fecaca,stroke:#dc2626,color:#000
```

---

## Section Dependencies

```mermaid
graph TD
    S0["Section 0: Setup"] --> S1["Section 1: Foundation"]
    S1 --> S2["Section 2: Core Concepts"]
    S2 --> S3["Section 3: Prompt & Harness"]
    S3 --> S4["Section 4: Context Engineering"]
    S4 --> S5["Section 5: Multi-Agent"]
    S4 --> S6["Section 6: MCP & Security"]
    S5 --> S7["Section 7: Vibe Coding"]
    S6 --> S7

    S2 -.->|"Skills & Rules dùng ở"| S7
    S3 -.->|"3-Layer Verify"| S7
```

> 💡 **Tip:** Sections 5 và 6 có thể học song song sau khi hoàn thành Section 4. Cả hai đều là nền tảng trực tiếp cho Section 7. Nếu bạn là **Non-Developer**, có thể hoàn thành chắc Section 0 → 4 + Bài 6.2 & 6.6 trước, sau đó làm Section 7 từ Bài 7.1 → 7.8 + 7.11!

---

## Time Estimate

| Section | Thời lượng | Tổng tích lũy |
|---|---|---|
| Section 0: Environment Setup | ~25 phút | ~0.5 giờ |
| Section 1: Foundation | ~2 giờ | 2.5 giờ |
| Section 2: Core Concepts | ~4 giờ | 6.5 giờ |
| Section 3: Prompt & Harness | ~2 giờ | 8.5 giờ |
| Section 4: Context Engineering | ~4-5 giờ | 12.5-13.5 giờ |
| Section 5: Multi-Agent | ~3-3.5 giờ | 15.5-17 giờ |
| Section 6: MCP & Security | ~3-3.5 giờ | 18.5-20.5 giờ |
| Section 7: Vibe Coding Projects | ~6-8 giờ | **24.5-28.5 giờ** |

---

<div align="center">

[← Quay về README](../README.md) · [📑 Mục lục](SUMMARY.md)

</div>
