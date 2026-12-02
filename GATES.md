# Gates: KumonGen 4.6.1 — Vocabulário Graduado EN/PT, Editor Vertical & Blindagem Sprint 6.1

OWNS: .gitignore, vocabulary-engine.js, progression-engine.js, student-profiles.js, tablet-player.js, tablet.html, gerador.js, matematica.js, portugues.js, ingles.js, matematica.html, portugues.html, ingles.html, index.html, kumon.css, sw.js, types.d.ts, tests/audio_gauntlet_suite.js, tests/ux_polishing_suite.js, tests/security_hardening_test.js, tests/content_quality_audit.js, tests/smoke_test_suite.js, tests/ux_ui_audit_suite.js

Scope: Motor adaptativo bidirecional, área dos pais, modo turma, impressão completa, vocabulário graduado em 4 degraus (EN/PT), editor vertical sem scroll horizontal, blindagem integral dos 10 bugs (Sprint 6.1) e migração completa para C:\dev\mathbook-main sem referências ao OneDrive.

- [x] G1: Tipagem estática (TypeScript JSCheck), Hardening 007 e Qualidade Curricular 25/25 passam sem regressões
  CHECK: node -e "const cp=require('child_process'); for(const cmd of [['npx',['tsc','-p','jsconfig.json']],['node',['tests/security_hardening_test.js']],['node',['tests/content_quality_audit.js']]]){const r=cp.spawnSync(cmd[0],cmd[1],{shell:true,stdio:'inherit'}); if(r.status!==0) process.exit(r.status||1);} console.log('G1_ALL_CORE_CHECKS_PASSED');"
  EXPECT: G1_ALL_CORE_CHECKS_PASSED
  EVIDENCE: automatic-evidence=v1; definition-sha256=b6f023de50aae84d02c119e7ef632f628eec79fdff47bba7845f98af8debdac2; exit=0; EXPECT=matched; output-sha256=46cfb4f895824215ffc04ea911942522a0444843ed838d8ce6e8ee81aa71b49c; output-bytes=9049; shell=C:\WINDOWS\system32\cmd.exe; cwd=C:\dev\mathbook-main; path=719b26bc1c3d/48 entries

- [x] G2: Motor adaptativo bidirecional, hesitações, Leitner espaçado e diagnóstico parental validados E2E
  CHECK: node tests/smoke_test_suite.js
  EXPECT: 100%)
  EVIDENCE: automatic-evidence=v1; definition-sha256=27c26828d1e790e996934c5708a9ea3cac8485f5f345d621fee5a25411361c7e; exit=0; EXPECT=matched; output-sha256=cc6666ef35e222882ba80371ed90b037b22cd696121da77b376179da6e71e0ce; output-bytes=5060; shell=C:\WINDOWS\system32\cmd.exe; cwd=C:\dev\mathbook-main; path=719b26bc1c3d/48 entries

- [x] G3: Senha híbrida dos pais (nome invertido + SHA-256 customizada), Radar de Fraquezas e travas de degrau validados E2E
  CHECK: node tests/smoke_test_suite.js
  EXPECT: ZERO falhas
  EVIDENCE: automatic-evidence=v1; definition-sha256=32eede65ef699fa05ab74a151e56d8335ef05c8bad6072b52564cea2b4531b02; exit=0; EXPECT=matched; output-sha256=ed17cfa571d47cf677e2631a3420033b4bd88249d4e34003a92faa5e299581ba; output-bytes=5060; shell=C:\WINDOWS\system32\cmd.exe; cwd=C:\dev\mathbook-main; path=719b26bc1c3d/48 entries

- [x] G4: Impressão direta multipágina (#kumon-print-spool + Gabarito), Caderno de Erros e Modo Turma validados E2E
  CHECK: node tests/smoke_test_suite.js
  EXPECT: Zero falhas de rede (404/500) em assets locais (falhas: 0)
  EVIDENCE: automatic-evidence=v1; definition-sha256=eb8d6fc5a29684d8bab3b5bf4513aea97f63dddacc7df4536dca3842f03c8265; exit=0; EXPECT=matched; output-sha256=9b342dbe2848fb27e9509fce973fa7c5ea05b8e0aa068aacd3825bcedd9d5f5d; output-bytes=5059; shell=C:\WINDOWS\system32\cmd.exe; cwd=C:\dev\mathbook-main; path=719b26bc1c3d/48 entries

- [x] G5: Auditoria responsiva UX/UI multi-telas (Mobile, Tablet, Desktop) com zero falhas e zero avisos
  CHECK: node tests/ux_ui_audit_suite.js
  EXPECT: AVISOS: 0
  EVIDENCE: automatic-evidence=v1; definition-sha256=f40682888d7cd5fa196772713d4ab4fbee1b03fcd5179e1131da8058446d54ce; exit=0; EXPECT=matched; output-sha256=37e10d0c218cbbbb867cffe8fb2a1a419049341ec0a4d693d688dcbfe49010ff; output-bytes=10864; shell=C:\WINDOWS\system32\cmd.exe; cwd=C:\dev\mathbook-main; path=9c43c7e0c761/48 entries

- [x] G6: Inspeção visual direta dos screenshots gerados (Editor Vertical na Sidebar Desktop, Modal Ampliado e Português Mobile)
  EVIDENCE: Inspecionados visualmente via read_file pós-Sprint 6.1: tests/screenshots_ux_audit/gen_ingles_vocab_sidebar_desktop.png (sidebar aberta sem scroll horizontal, Repetitions=1 gerando conjunto único na folha A4 e todos os controles alinhados), tests/screenshots_ux_audit/gen_ingles_vocab_modal_desktop.png (modal ampliado íntegro) e tests/screenshots_ux_audit/gen_portugues_vocab_sidebar_mobile.png (editor vertical mobile sem estouro).

- [x] G7: Hardening Real Sprint 5.1 — Suíte Adversarial P0/P1 e degraus progressivos auditados sem falhas
  CHECK: node -e "const cp=require('child_process'); for(const cmd of [['node',['tests/content_quality_audit.js']],['node',['tests/smoke_test_suite.js']]]){const r=cp.spawnSync(cmd[0],cmd[1],{shell:true,stdio:'inherit'}); if(r.status!==0) process.exit(r.status||1);} console.log('G7_HARDENING_51_ALL_PASS');"
  EXPECT: G7_HARDENING_51_ALL_PASS
  EVIDENCE: automatic-evidence=v1; definition-sha256=4f135f9c5f9b46889a30e0579c25db81336f19a7017ffd225a4e2b8c34313f98; exit=0; EXPECT=matched; output-sha256=286e877aa1960d22bd8d09d0be76e7699e09cba4356472cb7d08fcdb4d81b0e4; output-bytes=11952; shell=C:\WINDOWS\system32\cmd.exe; cwd=C:\dev\mathbook-main; path=719b26bc1c3d/48 entries

- [x] G8: Sprint 6 — Vocabulário graduado EN/PT, zero vazamento do Wizard, auto-split, isolamento por perfil, sync Papel↔Tablet e ZERO scroll horizontal na sidebar
  CHECK: node -e "const cp=require('child_process'); for(const cmd of [['node',['tests/content_quality_audit.js']],['node',['tests/smoke_test_suite.js']],['node',['tests/ux_ui_audit_suite.js']]]){const r=cp.spawnSync(cmd[0],cmd[1],{shell:true,stdio:'inherit'}); if(r.status!==0) process.exit(r.status||1);} console.log('G8_SPRINT6_VOCAB_ALL_PASS');"
  EXPECT: G8_SPRINT6_VOCAB_ALL_PASS
  EVIDENCE: automatic-evidence=v1; definition-sha256=45406c3014aa81c3c729f623918cf7ac7e27808e6b1b825089047c8b79cf5942; exit=0; EXPECT=matched; output-sha256=1b5839af8318ba62fdf1de39e571da99f957e745d26c139c9f6bac1083b52c27; output-bytes=22810; shell=C:\WINDOWS\system32\cmd.exe; cwd=C:\dev\mathbook-main; path=719b26bc1c3d/48 entries

- [x] G9: Sprint 6.1 — Blindagem XSS customVocab, frases I6/P8 multi-bloco, P7/I7 embaralhados sem distrator falso, P8/I6 desordenados no papel, P2/P5/P6 fiéis aos rótulos, #wordRepeat funcional e Leitner sem vazamento de nível superior
  CHECK: node -e "const cp=require('child_process'); for(const cmd of [['node',['tests/security_hardening_test.js']],['node',['tests/content_quality_audit.js']],['node',['tests/smoke_test_suite.js']]]){const r=cp.spawnSync(cmd[0],cmd[1],{shell:true,stdio:'inherit'}); if(r.status!==0) process.exit(r.status||1);} console.log('G9_SPRINT61_BUGFIX_ALL_PASS');"
  EXPECT: G9_SPRINT61_BUGFIX_ALL_PASS
  EVIDENCE: automatic-evidence=v1; definition-sha256=76a1579e73d778727a3baf332133d29f401094304398ee9f7ce39ddf44bcd30a; exit=0; EXPECT=matched; output-sha256=506c5e64f5e3912ac2d79866a0833a6bc8ea64c66ac6d53bdc7fb79437e7c854; output-bytes=14110; shell=C:\WINDOWS\system32\cmd.exe; cwd=C:\dev\mathbook-main; path=719b26bc1c3d/48 entries
