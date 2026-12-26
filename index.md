---
layout: default
title: Home
description: Backend systems (Go), security research, and writeups by satyaorz.
---

<section class="hero">
  <img class="pfp" src="https://github.com/satyaorz.png" alt="satyaorz profile picture">
  <div>
    <h1>satyaorz</h1>
    <p class="alias">alias: <code>0xSatya</code></p>
    <p class="muted">Backend systems (Go) · Security research</p>
    <div class="link-row">
      <a class="button" href="https://github.com/satyaorz">GitHub</a>
      <a class="button" href="https://www.linkedin.com/in/satyaorz">LinkedIn</a>
      <a class="button" href="https://x.com/satyaorz">X</a>
      <a class="button" href="/writeups/">Writeups</a>
    </div>
  </div>
</section>

## Projects

<div class="card-grid">
  <article class="card">
    <h3><a href="https://github.com/satyaorz/stratadb">StrataDB</a></h3>
    <p class="muted">Go · gRPC · Raft · LSM/WAL</p>
    <p>Replicated key-value store with revision-based CAS, 3-voter Raft mode, and a failover demo verified via SHA-256 digests.</p>
  </article>
  <article class="card">
    <h3><a href="https://github.com/satyaorz/dwdeie">DWDEIE</a></h3>
    <p class="muted">Go · PostgreSQL · Redis · Prometheus</p>
    <p>Async webhook delivery engine with transactional outbox, <code>SKIP LOCKED</code> workers, Redis concurrency caps, HMAC signing, and SSRF defense.</p>
  </article>
  <article class="card">
    <h3><a href="https://github.com/satyaorz/medvault">MedVault</a></h3>
    <p class="muted">Go · PostgreSQL · Redis · FastAPI · Next.js</p>
    <p>Personal health record pipeline separating LLM extraction from deterministic validation and staged transactional writes.</p>
  </article>
</div>

## Security

<div class="table-wrap">
  <table>
    <thead>
      <tr>
        <th>Platform</th>
        <th>Findings</th>
        <th>Notes</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><a href="https://immunefi.com/profile/satyaorz">Immunefi</a></td>
        <td>22 valid</td>
        <td>2026 rank #417 · 81% AC accuracy</td>
      </tr>
      <tr>
        <td><a href="https://cantina.xyz/u/satyaorz">Cantina</a></td>
        <td>8 public</td>
        <td>1H · 5M · 1L · 1 Info</td>
      </tr>
      <tr>
        <td><a href="https://hackenproof.com/hackers/satyaorz">HackenProof</a></td>
        <td>2 paid (+1 triaged)</td>
        <td>1C (<a href="https://hackenproof.com/reports/OVLRSCDD-204">Overlayer</a>) · 1H (0xMarket) · 1H triaged</td>
      </tr>
      <tr>
        <td><a href="https://audits.sherlock.xyz/watson/satyaorz">Sherlock</a></td>
        <td>1 paid</td>
        <td>1L</td>
      </tr>
    </tbody>
  </table>
</div>

## Writeups

- [PP Farming: Solving Both Challenges](/writeups/pp-farming/) - SEKAI-CTF 2026 blockchain writeup covering reentrancy, delegatecall, and storage collision.
