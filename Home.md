<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Harnessing AI Agents</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/reveal.js@5.1.0/dist/reveal.css">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/reveal.js@5.1.0/dist/theme/black.css">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/reveal.js@5.1.0/plugin/highlight/monokai.css">
  <style>
    :root {
      --cyan: #00e5ff;
      --teal: #1de9b6;
      --orange: #ff6d00;
      --green: #00e676;
      --dim: #888;
      --card-bg: rgba(255,255,255,0.06);
    }
    .reveal { font-size: 32px; }
    .reveal h1, .reveal h2, .reveal h3 { text-transform: none; }
    .reveal h1 { color: var(--cyan); font-size: 1.8em; font-weight: 800; }
    .reveal h2 { color: var(--cyan); font-size: 1.4em; font-weight: 700; }
    .reveal h3 { color: var(--teal); font-size: 1.1em; }
    .section-label {
      font-size: 0.55em;
      text-transform: uppercase;
      letter-spacing: 0.3em;
      color: var(--dim);
      margin-bottom: 0.2em;
    }
    .highlight-box {
      background: linear-gradient(135deg, rgba(0,229,255,0.12), rgba(29,233,182,0.08));
      border-left: 4px solid var(--cyan);
      padding: 0.6em 1em;
      margin: 0.6em 0;
      border-radius: 6px;
      font-size: 0.85em;
    }
    .warn-box {
      background: rgba(255,109,0,0.1);
      border-left: 4px solid var(--orange);
      padding: 0.6em 1em;
      margin: 0.6em 0;
      border-radius: 6px;
      font-size: 0.85em;
    }
    .green-box {
      background: rgba(0,230,118,0.1);
      border-left: 4px solid var(--green);
      padding: 0.6em 1em;
      margin: 0.6em 0;
      border-radius: 6px;
      font-size: 0.85em;
    }
    .two-col {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1.5em;
      text-align: left;
    }
    .three-col {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      gap: 1em;
      text-align: left;
    }
    .card {
      background: var(--card-bg);
      border-radius: 10px;
      padding: 0.7em 1em;
      border: 1px solid rgba(255,255,255,0.08);
    }
    .card h3 { margin: 0 0 0.3em 0; font-size: 0.9em; }
    .card p, .card li { font-size: 0.7em; margin: 0.2em 0; }
    .accent { color: var(--cyan); font-weight: bold; }
    .accent-green { color: var(--green); font-weight: bold; }
    .accent-orange { color: var(--orange); font-weight: bold; }
    .reveal pre { width: 100%; }
    .reveal pre code {
      font-size: 0.48em;
      line-height: 1.5;
      padding: 0.8em;
      border-radius: 8px;
      max-height: 420px;
    }
    .reveal ul, .reveal ol { font-size: 0.85em; }
    .reveal li { margin: 0.3em 0; }
    .reveal table { font-size: 0.65em; margin: 0 auto; }
    .reveal table th { background: rgba(0,229,255,0.15); color: var(--cyan); }
    .reveal table td, .reveal table th { padding: 0.4em 0.8em; border: 1px solid rgba(255,255,255,0.1); }
    .pipeline-step {
      background: var(--card-bg);
      border-radius: 10px;
      padding: 0.5em 0.8em;
      margin: 0.4em 0;
      border-left: 4px solid var(--cyan);
      font-size: 0.72em;
      text-align: left;
    }
    .pipeline-step .phase {
      color: var(--teal);
      font-weight: bold;
      font-size: 0.85em;
      text-transform: uppercase;
      letter-spacing: 0.1em;
    }
    .pipeline-arrow {
      color: var(--dim);
      font-size: 1.2em;
      margin: 0.1em 0;
    }
    .layer-stack .layer {
      padding: 0.45em 0.8em;
      margin: 0.25em 0;
      border-radius: 8px;
      font-size: 0.72em;
      text-align: left;
    }
    .layer-5 { background: linear-gradient(90deg, rgba(0,229,255,0.25), rgba(0,229,255,0.05)); border-left: 4px solid var(--cyan); }
    .layer-4 { background: linear-gradient(90deg, rgba(29,233,182,0.2), rgba(29,233,182,0.05)); border-left: 4px solid var(--teal); }
    .layer-3 { background: linear-gradient(90deg, rgba(0,230,118,0.2), rgba(0,230,118,0.05)); border-left: 4px solid var(--green); }
    .layer-2 { background: linear-gradient(90deg, rgba(255,109,0,0.2), rgba(255,109,0,0.05)); border-left: 4px solid var(--orange); }
    .layer-1 { background: linear-gradient(90deg, rgba(255,255,255,0.1), rgba(255,255,255,0.03)); border-left: 4px solid #666; }
    .tag {
      display: inline-block;
      background: rgba(0,229,255,0.15);
      color: var(--cyan);
      padding: 0.2em 0.6em;
      border-radius: 20px;
      font-size: 0.55em;
      margin: 0 0.2em;
    }
    .skill-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 0.6em;
      font-size: 0.75em;
    }
    .skill-card {
      background: var(--card-bg);
      border-radius: 8px;
      padding: 0.5em 0.8em;
      border: 1px solid rgba(255,255,255,0.06);
      text-align: left;
    }
    .skill-card strong { color: var(--teal); }
    .nested-layers {
      position: relative;
      text-align: center;
    }
    .nest {
      border: 2px solid;
      border-radius: 12px;
      padding: 0.6em;
      margin: 0 auto;
    }
    .nest-outer { border-color: var(--cyan); max-width: 90%; }
    .nest-mid { border-color: var(--teal); max-width: 95%; margin-top: 0.4em; }
    .nest-inner { border-color: var(--green); max-width: 95%; margin-top: 0.4em; }
    .nest-core { border-color: var(--orange); max-width: 95%; margin-top: 0.4em; background: rgba(255,109,0,0.05); }
    .nest-label { font-size: 0.6em; text-transform: uppercase; letter-spacing: 0.15em; margin-bottom: 0.3em; }
    .level-bar {
      display: grid;
      grid-template-columns: 80px 1fr 80px;
      gap: 0.5em;
      align-items: center;
      font-size: 0.7em;
      padding: 0.35em 0.5em;
      margin: 0.25em 0;
      border-radius: 6px;
      text-align: left;
    }
    .level-bar .time { text-align: right; color: var(--dim); font-size: 0.85em; }
  </style>
</head>
<body>
  <div class="reveal">
    <div class="slides">

      <!-- SLIDE 1: Title -->
      <section>
        <p class="section-label">AI Harnessing</p>
        <h1 style="font-size:2.2em; line-height:1.2;">Harnessing AI Agents</h1>
        <h3 style="color:#ccc; font-weight:400; font-size:0.9em;">From Prompting to Autonomous Dev</h3>
        <p style="color:var(--dim); font-size:0.75em; margin-top:1.5em;">Stop chatting with AI. Start building <span class="accent">systems</span> around it.</p>
        <div style="margin-top:2em;">
          <span class="tag">AI Harnessing</span>
          <span class="tag">Claude Code</span>
          <span class="tag">Superpowers</span>
          <span class="tag">Ralph</span>
        </div>
      </section>

      <!-- SLIDE 2: The Problem -->
      <section>
        <p class="section-label">The Problem</p>
        <h2>Most Teams Use AI Like This</h2>
        <div class="two-col">
          <div>
            <h3 style="color:var(--orange);">The Chatbot Pattern</h3>
            <pre><code class="language-plaintext" data-noescape>You: "Write me a function that..."
AI:  [code block]
You: "No, it should also handle..."
AI:  [revised code block]
You: "Now write tests for..."
AI:  [test code]
You: "Actually, wait, go back to..."</code></pre>
          </div>
          <div>
            <h3 class="accent-orange">What's wrong</h3>
            <ul>
              <li><span class="accent-orange">You are the loop.</span> Every decision, every retry goes through you.</li>
              <li><span class="accent-orange">Context dies.</span> Each session starts from zero.</li>
              <li><span class="accent-orange">No quality gates.</span> AI writes code, you eyeball it.</li>
              <li><span class="accent-orange">Doesn't scale.</span> Works for 1 function, breaks for 10 stories.</li>
            </ul>
          </div>
        </div>
      </section>

      <!-- SLIDE 3: What Is a Harness? -->
      <section>
        <section>
          <p class="section-label">The Core Concept</p>
          <h2>A Harness Is Structure Around AI</h2>
          <div style="display:grid; grid-template-columns:1fr 1fr; gap:0.8em; margin-top:0.5em;">
            <div class="card">
              <h3><span class="accent">1.</span> What to work on</h3>
              <p>PRDs, user stories, acceptance criteria</p>
            </div>
            <div class="card">
              <h3><span class="accent">2.</span> How to do it</h3>
              <p>TDD, systematic debugging. Rules the AI follows.</p>
            </div>
            <div class="card">
              <h3><span class="accent">3.</span> When to stop</h3>
              <p>Quality gates. Build must pass. Reviewers approve.</p>
            </div>
            <div class="card">
              <h3><span class="accent">4.</span> How to remember</h3>
              <p>CLAUDE.md, memory, progress files, git history</p>
            </div>
          </div>
          <div class="highlight-box" style="margin-top:0.6em; font-size:0.8em;">
            Without a harness, you are the <strong>orchestrator</strong>. With a harness, you are the <strong>architect</strong>.
          </div>
        </section>
        <section>
          <p class="section-label">The Core Concept</p>
          <h2>Three Harness Patterns</h2>
          <div class="card" style="margin:0.5em 0;">
            <h3><span class="accent">Feature Development</span></h3>
            <p>Ralph + Superpowers + Custom Reviewers</p>
          </div>
          <div class="card" style="margin:0.5em 0;">
            <h3><span class="accent">Context Synthesis</span></h3>
            <p>CLAUDE.md + Memory + MCP + Custom Agents</p>
          </div>
          <div class="card" style="margin:0.5em 0;">
            <h3><span class="accent">Ad-hoc Quality</span></h3>
            <p>/review skill with auto-triggered reviewers</p>
          </div>
        </section>
      </section>

      <!-- SLIDE 4: The Harness Stack -->
      <section>
        <section>
          <p class="section-label">The Stack</p>
          <h2>Five Layers of Harnessing</h2>
          <div class="layer-stack">
            <div class="layer layer-5">
              <strong style="color:var(--cyan);">5. Ralph</strong> (Automation) &mdash; The loop. Picks stories, implements, runs gates, retries. <em>Unattended.</em>
            </div>
            <div class="layer layer-4">
              <strong style="color:var(--teal);">4. Custom Reviewers</strong> (Domain) &mdash; Your codebase rules. Kafka offsets, Disruptor threading, migration constraints.
            </div>
            <div class="layer layer-3">
              <strong style="color:var(--green);">3. Superpowers</strong> (Methodology) &mdash; TDD, systematic debugging, structured planning. Generic.
            </div>
            <div class="layer layer-2">
              <strong style="color:var(--orange);">2. Hooks</strong> (Guardrails) &mdash; Runtime-enforced. Block commits if build fails. Can't skip.
            </div>
            <div class="layer layer-1">
              <strong style="color:#aaa;">1. Claude Code</strong> (Foundation) &mdash; Tool use, web search, MCP, skills, agents, memory.
            </div>
          </div>
        </section>
        <section>
          <p class="section-label">The Stack</p>
          <h2>Layer Responsibilities</h2>
          <div class="highlight-box" style="font-size:0.8em;">
            <strong>Hooks</strong> guarantee the floor.
            <strong style="color:var(--green);">Superpowers</strong> enforce methodology.
            <strong style="color:var(--teal);">Reviewers</strong> enforce domain rules.
            <strong style="color:var(--cyan);">Ralph</strong> automates the loop.
          </div>
        </section>
      </section>

      <!-- SLIDE 5: Pipeline Overview -->
      <section>
        <p class="section-label">Pipeline</p>
        <h2>Each Output Feeds the Next</h2>
        <div class="pipeline-step">
          <span class="phase">Phase 1 &mdash; Research</span><br>
          "How do competitors handle DEX PnL?" &rarr; <span class="accent">6 parallel agents</span> &rarr; <code>competitor-analysis.md</code>
        </div>
        <div class="pipeline-step">
          <span class="phase">Phase 2 &mdash; PRD</span><br>
          <code>competitor-analysis.md</code> &rarr; <span class="accent">/prd</span> (6 iterations) &rarr; <code>requirement.md</code> (v6)
        </div>
        <div class="pipeline-step">
          <span class="phase">Phase 3 &mdash; Design</span><br>
          <code>requirement.md</code> + codebase &rarr; <span class="accent">/brainstorm + /write-plan</span> &rarr; <code>CEDEFI_SERVICE_INTEGRATION.md</code>
        </div>
        <div class="pipeline-step">
          <span class="phase">Phase 4 &mdash; Convert</span><br>
          <code>requirement.md</code> &rarr; <span class="accent">/ralph</span> &rarr; <code>prd.json</code> (19 stories)
        </div>
        <div class="pipeline-step">
          <span class="phase">Phase 5 &mdash; Build</span><br>
          <code>prd.json</code> &rarr; <span class="accent">./ralph.sh</span> &rarr; 19 committed, tested, reviewed stories
        </div>
        <div class="highlight-box" style="font-size:0.7em; margin-top:0.5em;">
          Each phase produces an <strong>artifact</strong> that feeds the next. No context lost. Every link traceable.
        </div>
      </section>

      <!-- SLIDE 6: Setup -->
      <section>
        <p class="section-label">Getting Started</p>
        <h2>Setup in 60 Seconds</h2>
        <div class="two-col">
          <div>
            <h3>Install Superpowers</h3>
            <pre><code class="language-bash">$ /plugin install superpowers@claude-plugins-official</code></pre>
            <p style="font-size:0.7em; color:var(--dim);"><span class="accent">14 skills.</span> Auto-activate. No config needed.</p>
          </div>
          <div>
            <h3>Install Ralph</h3>
            <pre><code class="language-bash">$ /plugin marketplace add snarktank/ralph
$ /plugin install ralph-skills@ralph-marketplace</code></pre>
            <p style="font-size:0.7em; color:var(--dim);"><span class="accent">2 skills:</span> /prd + /ralph</p>
          </div>
        </div>
      </section>

      <!-- SLIDE 7: Phase 1 Research -->
      <section>
        <section>
          <p class="section-label">Phase 1</p>
          <h2>Parallel Research with Agent Teams</h2>
          <p style="font-size:0.75em; color:var(--dim);">6 agents dispatched simultaneously</p>
          <div class="two-col" style="margin-top:0.4em;">
            <div>
              <h3 style="font-size:0.8em;">Internal (codebase + Lark MCP)</h3>
              <div class="card" style="margin:0.3em 0;">
                <p><span class="accent">Agent 1:</span> OKX CeDeFi &rarr; Lark MCP &rarr; PnL shown, <em>no methodology</em></p>
              </div>
              <div class="card" style="margin:0.3em 0;">
                <p><span class="accent">Agent 2:</span> OKX CeFi Spot &rarr; counter-aggregation/ &rarr; <span class="accent-green">WAC formulas extracted</span></p>
              </div>
              <div class="card" style="margin:0.3em 0;">
                <p><span class="accent">Agent 3:</span> OKX DEX On-Chain &rarr; different model</p>
              </div>
            </div>
            <div>
              <h3 style="font-size:0.8em;">External (web search)</h3>
              <div class="card" style="margin:0.3em 0;">
                <p><span class="accent">Agent 4:</span> Bybit Alpha &rarr; no public PnL methodology</p>
              </div>
              <div class="card" style="margin:0.3em 0;">
                <p><span class="accent">Agent 5:</span> Binance Web3 &rarr; portfolio view, no per-trade PnL</p>
              </div>
              <div class="card" style="margin:0.3em 0;">
                <p><span class="accent">Agent 6:</span> Coinbase &rarr; <span class="accent-green">user-selectable cost basis</span></p>
              </div>
            </div>
          </div>
        </section>
        <section>
          <p class="section-label">Phase 1</p>
          <h2>Research Output</h2>
          <p style="font-size:0.8em;">Output: <span class="accent">9-section</span> competitor analysis document</p>
          <div class="highlight-box" style="margin-top:1em;">
            <strong>Key findings:</strong><br>
            No competitor publishes formulas <span class="accent-orange">(gap)</span>.<br>
            CeFi WAC is proven baseline <span class="accent-green">(reuse)</span>.<br>
            Gas fee coverage varies.
          </div>
        </section>
      </section>

      <!-- SLIDE 8: Phase 2 PRD -->
      <section>
        <p class="section-label">Phase 2</p>
        <h2>Research &rarr; Structured Requirements</h2>
        <p style="font-size:0.75em;">Input: <code>competitor-analysis.md</code></p>
        <div style="text-align:left; margin:0.5em auto; max-width:85%;">
          <p style="font-size:0.78em;"><span class="accent">Q1:</span> Coinbase offers FIFO/LIFO/HIFO/WAC. Which for v1?<br>&rarr; <strong>WAC</strong> (matches CEX)</p>
          <p style="font-size:0.78em;"><span class="accent">Q2:</span> Meme tokens span 15+ orders of magnitude.<br>&rarr; <strong>BigDecimal DECIMAL(38,18)</strong></p>
          <p style="font-size:0.78em;"><span class="accent">Q3:</span> Bybit/Binance skip unrealized PnL. Include?<br>&rarr; <strong>Yes</strong> (differentiation)</p>
        </div>
        <div class="green-box" style="font-size:0.75em; margin-top:0.5em;">
          Output: <code>requirement.md</code> (v6) &mdash; 8 user stories with formulas, schema, edge cases.<br>
          Every decision traces to a competitor finding.
        </div>
      </section>

      <!-- SLIDE 9: Phase 3 Design -->
      <section>
        <p class="section-label">Phase 3</p>
        <h2>PRD + Codebase &rarr; Blueprint</h2>
        <p style="font-size:0.75em;">Input: <code>requirement.md</code> + existing codebase</p>
        <div class="card" style="margin:0.8em 0;">
          <h3><span class="accent">/brainstorm</span></h3>
          <p>DTS module vs Flink job vs REST callback?</p>
          <p>Agent explored 3 codebases &rarr; recommended <strong style="color:var(--green);">Flink</strong> (DTS is partition-pinned, Flink has native windowing)</p>
        </div>
        <div class="card" style="margin:0.8em 0;">
          <h3><span class="accent">/write-plan</span></h3>
          <p>&rarr; <code>CEDEFI_SERVICE_INTEGRATION.md</code> (12 sections)</p>
          <p>Adapted CEX WAC patterns: <code>double</code> &rarr; <code>BigDecimal</code>, <code>coinId</code> &rarr; <code>chainIndex+tokenAddress</code></p>
        </div>
      </section>

      <!-- SLIDE 10: Three-Agent Team -->
      <section>
        <p class="section-label">Under the Hood</p>
        <h2>Three-Agent Team</h2>
        <div style="display:grid; grid-template-columns:1fr 1fr 1fr; gap:0.8em; margin-top:0.8em;">
          <div class="card">
            <h3 style="color:var(--cyan);">Implementer</h3>
            <p>Git worktree, writes code + tests.</p>
            <p style="color:var(--dim); font-style:italic;">"Bad work is worse than no work."</p>
          </div>
          <div class="card">
            <h3 style="color:var(--orange);">Spec Reviewer</h3>
            <p>Reads <em>actual code</em>, doesn't trust self-report. Adversarial.</p>
          </div>
          <div class="card">
            <h3 style="color:var(--green);">Quality Reviewer</h3>
            <p>Structure, decomposition, test quality.</p>
          </div>
        </div>
        <div class="warn-box" style="margin-top:1em; font-size:0.8em;">
          Spec reviewer is told: <em>"The implementer finished suspiciously quickly."</em>
        </div>
      </section>

      <!-- SLIDE 11: Superpowers Skills -->
      <section>
        <p class="section-label">Superpowers</p>
        <h2>14 Skills That Activate Automatically</h2>
        <div class="skill-grid" style="margin-top:0.6em;">
          <div class="skill-card">
            <strong>Testing</strong><br>
            TDD (red-green-refactor)
          </div>
          <div class="skill-card">
            <strong>Debugging</strong><br>
            Systematic 4-phase, verification-before-completion
          </div>
          <div class="skill-card">
            <strong>Collaboration</strong><br>
            Parallel agents, subagent teams, git worktrees
          </div>
          <div class="skill-card">
            <strong>Planning</strong><br>
            Brainstorming, write/execute plans
          </div>
          <div class="skill-card">
            <strong>Review</strong><br>
            Structured code review
          </div>
          <div class="skill-card">
            <strong>+ 9 more</strong><br>
            Auto-activated based on context
          </div>
        </div>
      </section>

      <!-- SLIDE 12: Phase 4 Convert -->
      <section>
        <p class="section-label">Phase 4</p>
        <h2>PRD &rarr; prd.json</h2>
        <p style="font-size:0.75em;"><code>/ralph Convert @requirement.md</code></p>
        <pre><code class="language-json">{
  "project": "okcoin-dex-pnl",
  "branchName": "ralph/dex-pnl-wac-pipeline",
  "userStories": [
    {
      "id": "US-001",
      "title": "Create database schema",
      "acceptanceCriteria": ["..."],
      "passes": false
    }
  ]
}</code></pre>
        <div class="two-col" style="font-size:0.75em; margin-top:0.5em;">
          <div>
            <p><span class="accent">Right-sized stories:</span></p>
            <p>US-001 (3 tables), US-005 (BUY only), US-006 (SELL only)</p>
          </div>
          <div>
            <div class="highlight-box" style="font-size:0.9em;">
              Rule: if you can't describe it in <strong>2-3 sentences</strong>, it's too big.
            </div>
          </div>
        </div>
      </section>

      <!-- SLIDE 13: Phase 5 Ralph Loop -->
      <section>
        <p class="section-label">Phase 5</p>
        <h2>One Command. Walk Away.</h2>
        <pre><code class="language-bash">$ ./ralph.sh 20</code></pre>
        <p style="font-size:0.7em; color:var(--dim); margin-top:0.3em;">Real iteration trace (US-005 WAC BUY):</p>
        <div style="display:flex; flex-wrap:wrap; gap:0.4em; justify-content:center; margin-top:0.5em;">
          <span class="tag" style="font-size:0.6em;">1. Pick story</span>
          <span style="color:var(--dim);">&rarr;</span>
          <span class="tag" style="font-size:0.6em;">2. Read learnings</span>
          <span style="color:var(--dim);">&rarr;</span>
          <span class="tag" style="font-size:0.6em;">3. TDD (HACHI token test)</span>
          <span style="color:var(--dim);">&rarr;</span>
          <span class="tag" style="font-size:0.6em;">4. Build passes</span>
          <span style="color:var(--dim);">&rarr;</span>
          <span class="tag" style="font-size:0.6em;">5. Commit</span>
          <span style="color:var(--dim);">&rarr;</span>
          <span class="tag" style="font-size:0.6em; background:rgba(0,230,118,0.2); color:var(--green);">6. Reviewer: APPROVED</span>
          <span style="color:var(--dim);">&rarr;</span>
          <span class="tag" style="font-size:0.6em;">7. passes: true</span>
          <span style="color:var(--dim);">&rarr;</span>
          <span class="tag" style="font-size:0.6em;">8. Log learnings</span>
        </div>
        <div class="green-box" style="margin-top:0.8em; font-size:0.8em;">
          Output: <strong>19 committed stories</strong>, all tested and reviewed.
        </div>
      </section>

      <!-- SLIDE 14: Architecture -->
      <section>
        <section>
          <p class="section-label">The Synergy</p>
          <h2>How It All Fits Together</h2>
          <div class="nested-layers" style="margin-top:0.5em;">
            <div class="nest nest-outer">
              <div class="nest-label" style="color:var(--cyan);">Ralph Loop</div>
              <div class="nest nest-mid">
                <div class="nest-label" style="color:var(--teal);">Claude Code Instance</div>
                <div class="nest nest-inner">
                  <div class="nest-label" style="color:var(--green);">Superpowers (implementer + spec + quality)</div>
                  <div class="nest nest-core">
                    <div class="nest-label" style="color:var(--orange);">Custom Reviewers (architecture, Kafka, concurrency, migration)</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>
        <section>
          <p class="section-label">The Synergy</p>
          <h2>Two Review Layers</h2>
          <table>
            <thead>
              <tr><th>Layer</th><th>When</th><th>Focus</th></tr>
            </thead>
            <tbody>
              <tr>
                <td><span class="accent-green">Superpowers</span></td>
                <td>During dev</td>
                <td>Code quality, spec compliance</td>
              </tr>
              <tr>
                <td><span class="accent-orange">Custom Reviewers</span></td>
                <td>After commit</td>
                <td>Domain rules (offsets, threading, migration)</td>
              </tr>
            </tbody>
          </table>
        </section>
      </section>

      <!-- SLIDE 15: Quality Gates -->
      <section>
        <section>
          <p class="section-label">Quality</p>
          <h2>Four Layers of Gates</h2>
          <div class="layer-stack">
            <div class="layer layer-1">
              <strong>1. Hooks</strong> &mdash; Every edit/commit, <span class="accent-orange">can't skip</span> (compile, block commit, verify clean)
            </div>
            <div class="layer layer-3">
              <strong style="color:var(--green);">2. Superpowers</strong> &mdash; TDD, spec review, code quality
            </div>
            <div class="layer layer-4">
              <strong style="color:var(--teal);">3. Build Gate</strong> &mdash; <code>mvn -Pqa verify</code>
            </div>
            <div class="layer layer-5">
              <strong style="color:var(--cyan);">4. Domain Reviewers</strong> &mdash; Auto-triggered, parallel, any rejection &rarr; retry
            </div>
          </div>
        </section>
        <section>
          <p class="section-label">Quality</p>
          <h2>Rejection Flow</h2>
          <div style="text-align:center; margin-top:1em;">
            <span class="tag" style="background:rgba(255,109,0,0.2); color:var(--orange);">Reviewer rejects</span>
            <span style="color:var(--dim); font-size:1.2em;"> &rarr; </span>
            <span class="tag">qaFeedback written</span>
            <span style="color:var(--dim); font-size:1.2em;"> &rarr; </span>
            <span class="tag" style="background:rgba(0,230,118,0.2); color:var(--green);">Next iteration fixes specific issue</span>
          </div>
          <div class="highlight-box" style="margin-top:1.5em; font-size:0.8em;">
            <code>/review</code> gives the same gates outside Ralph.
          </div>
        </section>
      </section>

      <!-- SLIDE 16: Custom Reviewers -->
      <section>
        <p class="section-label">Custom Reviewers</p>
        <h2>Your Domain Expertise, Codified</h2>
        <div class="two-col">
          <div>
            <h3>Reviewer Anatomy</h3>
            <pre><code class="language-yaml" style="font-size:0.45em;">name: Kafka Correctness Reviewer
triggers:
  - "*.kafka.*"
  - "*Consumer*"
  - "*Producer*"
rules:
  - Offsets committed AFTER processing
  - Exactly-once via idempotent writes
  - Consumer group isolation per app
  - Dead-letter queue for poison pills</code></pre>
          </div>
          <div>
            <h3>Auto-Discovery Flow</h3>
            <div class="pipeline-step" style="border-left-color:var(--teal);">
              <span class="accent">Commit</span> lands
            </div>
            <div class="pipeline-step" style="border-left-color:var(--teal);">
              Scan <code>.claude/agents/</code> &rarr; match triggers
            </div>
            <div class="pipeline-step" style="border-left-color:var(--teal);">
              <span class="accent-green">3 of 4 match</span> &rarr; dispatch in parallel
            </div>
            <div class="highlight-box" style="font-size:0.8em; margin-top:0.5em;">
              Adding a reviewer = <strong>creating a .md file</strong>. No config changes.
            </div>
          </div>
        </div>
      </section>

      <!-- SLIDE 17: Case Studies -->
      <section>
        <p class="section-label">Case Studies</p>
        <h2>Same Concept. Different Shapes.</h2>
        <div class="two-col" style="margin-top:0.5em;">
          <div class="card">
            <h3 style="color:var(--cyan);">Case 1: DEX PnL</h3>
            <p style="font-size:0.7em; color:var(--dim);">Build loop</p>
            <p style="font-size:0.72em;">Ralph + Superpowers + Reviewers</p>
            <p style="font-size:0.65em; color:var(--dim);">Research &rarr; PRD &rarr; Design &rarr; prd.json &rarr; ralph.sh</p>
            <p style="font-size:0.75em; margin-top:0.5em;">Human: <span class="accent">~20% time</span>, <span class="accent-green">~80% value</span></p>
          </div>
          <div class="card">
            <h3 style="color:var(--teal);">Case 2: AWS Migration</h3>
            <p style="font-size:0.7em; color:var(--dim);">Context synthesis</p>
            <p style="font-size:0.72em;">CLAUDE.md + Memory + Lark MCP + Agents</p>
            <p style="font-size:0.65em; color:var(--dim);">Wiki &rarr; codebase exploration &rarr; assessments &rarr; plan</p>
            <p style="font-size:0.75em; margin-top:0.5em;">AI <span class="accent">synthesizes</span>, human <span class="accent-green">decides</span></p>
          </div>
        </div>
      </section>

      <!-- SLIDE 18: How to Start -->
      <section>
        <p class="section-label">Getting Started</p>
        <h2>Build Your Harness Incrementally</h2>
        <div style="max-width:80%; margin:0.5em auto;">
          <div class="level-bar" style="background:rgba(255,255,255,0.03);">
            <span style="color:var(--dim);">Level 0</span>
            <span>Raw AI (chat, prompt)</span>
            <span class="time"></span>
          </div>
          <div class="level-bar" style="background:rgba(0,229,255,0.08);">
            <span class="accent">Level 1</span>
            <span><strong>CLAUDE.md</strong> &mdash; highest leverage</span>
            <span class="time">30 min</span>
          </div>
          <div class="level-bar" style="background:rgba(255,109,0,0.08);">
            <span class="accent-orange">Level 2</span>
            <span><strong>Hooks</strong> &mdash; can't-skip gates</span>
            <span class="time">15 min</span>
          </div>
          <div class="level-bar" style="background:rgba(0,230,118,0.08);">
            <span class="accent-green">Level 3</span>
            <span><strong>Superpowers</strong> &mdash; methodology</span>
            <span class="time">5 min</span>
          </div>
          <div class="level-bar" style="background:rgba(29,233,182,0.08);">
            <span style="color:var(--teal); font-weight:bold;">Level 4</span>
            <span><strong>Reviewers</strong> &mdash; domain rules</span>
            <span class="time">1-2 hrs</span>
          </div>
          <div class="level-bar" style="background:rgba(0,229,255,0.12);">
            <span class="accent">Level 5</span>
            <span><strong>Ralph</strong> &mdash; full automation</span>
            <span class="time">15 min</span>
          </div>
        </div>
        <div class="highlight-box" style="font-size:0.8em; margin-top:0.5em;">
          Most teams at Level 0. Getting to <strong>Level 1</strong> is transformative.
        </div>
      </section>

      <!-- SLIDE 19: Closing -->
      <section>
        <p class="section-label">The Takeaway</p>
        <h1 style="font-size:1.6em;">The AI Is Not the Product.<br><span style="color:var(--teal);">The Harness Is.</span></h1>
        <div style="text-align:left; max-width:75%; margin:1em auto 0;">
          <p style="font-size:0.8em;"><span class="accent">1.</span> Harness = <strong>what</strong> + <strong>how</strong> + <strong>when to stop</strong> + <strong>how to remember</strong></p>
          <p style="font-size:0.8em;"><span class="accent">2.</span> Your <strong>domain expertise</strong> is the moat. Codify it.</p>
          <p style="font-size:0.8em;"><span class="accent">3.</span> Start with <strong>CLAUDE.md</strong>.</p>
        </div>
        <div style="margin-top:1.5em;">
          <p style="font-size:0.6em; color:var(--dim);">
            Research &rarr; <code>/prd</code> &rarr; <code>/brainstorm</code> &rarr; <code>/ralph</code> &rarr; <code>./ralph.sh</code> &rarr; <span class="accent-green">Shipped</span>
          </p>
          <div style="margin-top:1em;">
            <span class="tag">Superpowers</span>
            <span class="tag">Ralph</span>
            <span class="tag">Claude Code</span>
          </div>
        </div>
        <p style="font-size:1.2em; margin-top:1.2em; color:var(--cyan);">Questions?</p>
      </section>

    </div>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/reveal.js@5.1.0/dist/reveal.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/reveal.js@5.1.0/plugin/highlight/highlight.js"></script>
  <script>
    Reveal.initialize({
      hash: true,
      slideNumber: true,
      transition: 'none',
      backgroundTransition: 'none',
      plugins: [RevealHighlight],
      width: 1280,
      height: 720,
    });
  </script>
</body>
</html>
