import { useState, useEffect, useRef } from "react";

const COLORS = {
  bg: "#0A0A08",
  bgCard: "#111110",
  bgCardHover: "#181816",
  border: "#2A2A26",
  borderLight: "#3A3A34",
  gold: "#C9A84C",
  goldLight: "#E8C76A",
  goldDim: "#8A6E2F",
  text: "#F0EDE4",
  textMuted: "#9A9588",
  textDim: "#5A5750",
  accent: "#2D5A3D",
  accentLight: "#3A7A52",
  red: "#8B3A3A",
  redLight: "#C05050",
};

const FONT_DISPLAY = "'Playfair Display', Georgia, serif";
const FONT_BODY = "'DM Sans', sans-serif";
const FONT_MONO = "'DM Mono', monospace";

function ScoreBar({ label, value, color = COLORS.gold }) {
  const [width, setWidth] = useState(0);
  useEffect(() => {
    setTimeout(() => setWidth(value), 100);
  }, [value]);
  return (
    <div style={{ marginBottom: 12 }}>
      <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 4 }}>
        <span style={{ fontSize: 12, color: COLORS.textMuted, fontFamily: FONT_BODY }}>{label}</span>
        <span style={{ fontSize: 12, color, fontFamily: FONT_MONO, fontWeight: 600 }}>{value}%</span>
      </div>
      <div style={{ height: 4, background: "#1E1E1A", borderRadius: 2, overflow: "hidden" }}>
        <div style={{ height: "100%", width: `${width}%`, background: `linear-gradient(90deg, ${color}88, ${color})`, borderRadius: 2, transition: "width 1.2s cubic-bezier(0.16, 1, 0.3, 1)" }} />
      </div>
    </div>
  );
}

function Badge({ children, color = COLORS.gold }) {
  return (
    <span style={{ fontSize: 10, fontFamily: FONT_MONO, letterSpacing: "0.12em", textTransform: "uppercase", color, border: `1px solid ${color}44`, borderRadius: 2, padding: "3px 8px", display: "inline-block" }}>
      {children}
    </span>
  );
}

function PriceCard({ plan, price, desc, features, highlight, cta, onSelect }) {
  const [hover, setHover] = useState(false);
  return (
    <div
      onMouseEnter={() => setHover(true)}
      onMouseLeave={() => setHover(false)}
      onClick={() => onSelect(plan)}
      style={{
        flex: 1,
        minWidth: 200,
        border: highlight ? `1px solid ${COLORS.gold}` : `1px solid ${hover ? COLORS.borderLight : COLORS.border}`,
        borderRadius: 8,
        padding: "24px 20px",
        background: highlight ? "#15130B" : hover ? COLORS.bgCardHover : COLORS.bgCard,
        cursor: "pointer",
        transition: "all 0.2s ease",
        position: "relative",
      }}
    >
      {highlight && (
        <div style={{ position: "absolute", top: -10, left: "50%", transform: "translateX(-50%)", background: COLORS.gold, color: "#0A0A08", fontSize: 10, fontFamily: FONT_MONO, letterSpacing: "0.1em", padding: "3px 12px", borderRadius: 20, whiteSpace: "nowrap", fontWeight: 700 }}>
          MAIS POPULAR
        </div>
      )}
      <div style={{ fontFamily: FONT_BODY, fontSize: 13, color: COLORS.textMuted, marginBottom: 6 }}>{plan}</div>
      <div style={{ fontFamily: FONT_DISPLAY, fontSize: 32, color: highlight ? COLORS.goldLight : COLORS.text, marginBottom: 4, lineHeight: 1 }}>
        {price === 0 ? "Grátis" : `R$${price}`}
        {price > 0 && <span style={{ fontSize: 14, color: COLORS.textMuted, fontFamily: FONT_BODY }}>/mês</span>}
      </div>
      <div style={{ fontSize: 12, color: COLORS.textDim, fontFamily: FONT_BODY, marginBottom: 16, lineHeight: 1.5 }}>{desc}</div>
      <div style={{ borderTop: `1px solid ${COLORS.border}`, paddingTop: 16, marginBottom: 16 }}>
        {features.map((f, i) => (
          <div key={i} style={{ display: "flex", alignItems: "flex-start", gap: 8, marginBottom: 8 }}>
            <span style={{ color: highlight ? COLORS.gold : COLORS.accentLight, fontSize: 13, lineHeight: "18px", flexShrink: 0 }}>✓</span>
            <span style={{ fontSize: 12, color: COLORS.textMuted, fontFamily: FONT_BODY, lineHeight: "18px" }}>{f}</span>
          </div>
        ))}
      </div>
      <button style={{
        width: "100%", padding: "10px 0", borderRadius: 4, cursor: "pointer",
        background: highlight ? COLORS.gold : "transparent",
        border: `1px solid ${highlight ? COLORS.gold : COLORS.borderLight}`,
        color: highlight ? "#0A0A08" : COLORS.textMuted,
        fontFamily: FONT_BODY, fontSize: 13, fontWeight: 600, transition: "all 0.2s",
      }}>
        {cta}
      </button>
    </div>
  );
}

function TestimonialCard({ name, role, text }) {
  return (
    <div style={{ border: `1px solid ${COLORS.border}`, borderRadius: 8, padding: "20px", background: COLORS.bgCard, flex: 1, minWidth: 200 }}>
      <div style={{ fontSize: 24, color: COLORS.goldDim, fontFamily: FONT_DISPLAY, marginBottom: 8, lineHeight: 1 }}>"</div>
      <p style={{ fontSize: 13, color: COLORS.textMuted, fontFamily: FONT_BODY, lineHeight: 1.7, marginBottom: 16 }}>{text}</p>
      <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
        <div style={{ width: 32, height: 32, borderRadius: "50%", background: `linear-gradient(135deg, ${COLORS.goldDim}, ${COLORS.border})`, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 12, color: COLORS.gold, fontFamily: FONT_MONO, fontWeight: 700 }}>
          {name[0]}
        </div>
        <div>
          <div style={{ fontSize: 12, color: COLORS.text, fontFamily: FONT_BODY, fontWeight: 600 }}>{name}</div>
          <div style={{ fontSize: 11, color: COLORS.textDim, fontFamily: FONT_BODY }}>{role}</div>
        </div>
      </div>
    </div>
  );
}

const ANALYSIS_DIMENSIONS = [
  { key: "pain", label: "Intensidade da Dor" },
  { key: "market", label: "Tamanho do Mercado" },
  { key: "competition", label: "Vantagem Competitiva" },
  { key: "monetization", label: "Potencial de Monetização" },
  { key: "urgency", label: "Urgência da Solução" },
];

function parseScores(text) {
  const scores = {};
  ANALYSIS_DIMENSIONS.forEach(({ key }) => {
    const match = text.match(new RegExp(`"${key}"\\s*:\\s*(\\d+)`));
    if (match) scores[key] = parseInt(match[1]);
  });
  return scores;
}

function parseSection(text, tag) {
  const match = text.match(new RegExp(`<${tag}>([\s\S]*?)</${tag}>`));
  return match ? match[1].trim() : "";
}

export default function ValidaIdeia() {
  const [email, setEmail] = useState("");
  const [idea, setIdea] = useState("");
  const [loading, setLoading] = useState(false);
  const [result, setResult] = useState(null);
  const [waitlist, setWaitlist] = useState(247);
  const [joined, setJoined] = useState(false);
  const [activeSection, setActiveSection] = useState("hero");
  const [selectedPlan, setSelectedPlan] = useState(null);
  const [streamText, setStreamText] = useState("");
  const analysisRef = useRef(null);

  const sections = [
    { id: "hero", label: "Início" },
    { id: "validar", label: "Validar Ideia" },
    { id: "como", label: "Como Funciona" },
    { id: "precos", label: "Preços" },
  ];

  const scrollTo = (id) => {
    document.getElementById(id)?.scrollIntoView({ behavior: "smooth" });
    setActiveSection(id);
  };

  const handleJoinWaitlist = () => {
    if (!email || joined) return;
    setWaitlist(w => w + 1);
    setJoined(true);
  };

  const handleValidate = async () => {
    if (!idea.trim() || loading) return;
    setLoading(true);
    setResult(null);
    setStreamText("");

    const prompt = `Você é um especialista em validação de micro-SaaS e startups. Analise esta ideia de negócio e responda EXATAMENTE neste formato:

IDEIA: ${idea}

Responda assim:
<scores>
{
  "pain": [número 0-100],
  "market": [número 0-100],
  "competition": [número 0-100],
  "monetization": [número 0-100],
  "urgency": [número 0-100]
}
</scores>

<verdict>Uma frase curta e direta sobre o potencial geral (máx 15 palavras)</verdict>

<icp>Descreva em 2 frases quem é o cliente ideal para esta solução.</icp>

<risks>Liste 2-3 riscos principais em formato de lista curta (máx 8 palavras cada)</risks>

<actions>Liste 3 próximas ações concretas de validação para esta ideia (máx 10 palavras cada)</actions>

Seja direto e honesto. Não use markdown fora das tags. Responda em português.`;

    try {
      const response = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-20250514",
          max_tokens: 1000,
          stream: true,
          messages: [{ role: "user", content: prompt }],
        }),
      });

      const reader = response.body.getReader();
      const decoder = new TextDecoder();
      let full = "";

      while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        const chunk = decoder.decode(value);
        const lines = chunk.split("\n");
        for (const line of lines) {
          if (line.startsWith("data: ")) {
            try {
              const data = JSON.parse(line.slice(6));
              if (data.type === "content_block_delta" && data.delta?.text) {
                full += data.delta.text;
                setStreamText(full);
              }
            } catch {}
          }
        }
      }

      const scores = parseScores(full);
      const verdict = parseSection(full, "verdict");
      const icp = parseSection(full, "icp");
      const risks = parseSection(full, "risks");
      const actions = parseSection(full, "actions");
      const overall = scores ? Math.round(Object.values(scores).reduce((a, b) => a + b, 0) / Object.keys(scores).length) : 50;

      setResult({ scores, verdict, icp, risks, actions, overall });
      setStreamText("");
      setTimeout(() => analysisRef.current?.scrollIntoView({ behavior: "smooth" }), 100);
    } catch (err) {
      setResult({ error: "Erro ao analisar. Tente novamente." });
    }
    setLoading(false);
  };

  const getScoreColor = (score) => {
    if (score >= 70) return COLORS.accentLight;
    if (score >= 45) return COLORS.gold;
    return COLORS.redLight;
  };

  const getScoreLabel = (score) => {
    if (score >= 75) return "Alta Viabilidade";
    if (score >= 55) return "Moderada";
    if (score >= 35) return "Atenção Necessária";
    return "Alto Risco";
  };

  return (
    <div style={{ background: COLORS.bg, minHeight: "100vh", color: COLORS.text, fontFamily: FONT_BODY, overflowX: "hidden" }}>
      <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&family=DM+Sans:wght@300;400;500;600&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet" />

      {/* NAV */}
      <nav style={{ position: "fixed", top: 0, left: 0, right: 0, zIndex: 100, background: `${COLORS.bg}E8`, backdropFilter: "blur(12px)", borderBottom: `1px solid ${COLORS.border}` }}>
        <div style={{ maxWidth: 960, margin: "0 auto", padding: "0 24px", height: 56, display: "flex", alignItems: "center", justifyContent: "space-between" }}>
          <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
            <div style={{ width: 20, height: 20, borderRadius: 4, background: COLORS.gold, display: "flex", alignItems: "center", justifyContent: "center" }}>
              <div style={{ width: 8, height: 8, background: COLORS.bg, borderRadius: 1 }} />
            </div>
            <span style={{ fontFamily: FONT_DISPLAY, fontSize: 16, color: COLORS.text, fontWeight: 600, letterSpacing: "-0.02em" }}>ValidaIdeia</span>
          </div>
          <div style={{ display: "flex", gap: 4 }}>
            {sections.map(s => (
              <button key={s.id} onClick={() => scrollTo(s.id)} style={{
                padding: "6px 12px", borderRadius: 4, border: "none", cursor: "pointer", fontSize: 12,
                background: activeSection === s.id ? COLORS.bgCard : "transparent",
                color: activeSection === s.id ? COLORS.text : COLORS.textMuted,
                fontFamily: FONT_BODY, transition: "all 0.2s",
              }}>{s.label}</button>
            ))}
          </div>
          <button onClick={() => scrollTo("validar")} style={{ padding: "7px 16px", borderRadius: 4, background: COLORS.gold, border: "none", color: "#0A0A08", fontSize: 12, fontFamily: FONT_BODY, fontWeight: 600, cursor: "pointer", letterSpacing: "0.02em" }}>
            Validar Agora →
          </button>
        </div>
      </nav>

      {/* HERO */}
      <section id="hero" style={{ maxWidth: 960, margin: "0 auto", padding: "120px 24px 80px" }}>
        <div style={{ textAlign: "center", marginBottom: 48 }}>
          <Badge>Beta Aberto · {waitlist} na fila</Badge>
          <h1 style={{ fontFamily: FONT_DISPLAY, fontSize: "clamp(36px, 6vw, 64px)", fontWeight: 700, lineHeight: 1.1, letterSpacing: "-0.03em", margin: "20px 0 16px", background: `linear-gradient(135deg, ${COLORS.text} 40%, ${COLORS.goldLight})`, WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent" }}>
            Valide sua ideia de SaaS<br /><em>antes de construir</em>
          </h1>
          <p style={{ fontSize: 17, color: COLORS.textMuted, maxWidth: 480, margin: "0 auto 32px", lineHeight: 1.7 }}>
            Use IA para analisar viabilidade de mercado, identificar riscos e descobrir os próximos passos antes de escrever uma linha de código.
          </p>
          <div style={{ display: "flex", gap: 8, justifyContent: "center", flexWrap: "wrap" }}>
            <button onClick={() => scrollTo("validar")} style={{ padding: "12px 28px", borderRadius: 4, background: COLORS.gold, border: "none", color: "#0A0A08", fontSize: 14, fontFamily: FONT_BODY, fontWeight: 600, cursor: "pointer" }}>
              Validar minha ideia grátis
            </button>
            <button onClick={() => scrollTo("como")} style={{ padding: "12px 24px", borderRadius: 4, background: "transparent", border: `1px solid ${COLORS.border}`, color: COLORS.textMuted, fontSize: 14, fontFamily: FONT_BODY, cursor: "pointer" }}>
              Ver como funciona
            </button>
          </div>
        </div>

        {/* Stats */}
        <div style={{ display: "flex", gap: 1, justifyContent: "center", flexWrap: "wrap" }}>
          {[["2.400+", "ideias analisadas"], ["89%", "acurácia vs. mercado"], ["< 30s", "por análise"], ["Grátis", "para começar"]].map(([num, label], i) => (
            <div key={i} style={{ flex: "0 0 auto", padding: "20px 28px", textAlign: "center", borderRight: i < 3 ? `1px solid ${COLORS.border}` : "none" }}>
              <div style={{ fontFamily: FONT_DISPLAY, fontSize: 28, fontWeight: 700, color: COLORS.gold, letterSpacing: "-0.02em" }}>{num}</div>
              <div style={{ fontSize: 12, color: COLORS.textDim, fontFamily: FONT_BODY, marginTop: 4 }}>{label}</div>
            </div>
          ))}
        </div>
      </section>

      {/* VALIDATOR */}
      <section id="validar" style={{ maxWidth: 960, margin: "0 auto", padding: "60px 24px" }}>
        <div style={{ textAlign: "center", marginBottom: 40 }}>
          <h2 style={{ fontFamily: FONT_DISPLAY, fontSize: 36, fontWeight: 600, letterSpacing: "-0.02em", marginBottom: 8 }}>Analise sua ideia</h2>
          <p style={{ fontSize: 14, color: COLORS.textMuted }}>Descreva o problema que você resolve e para quem</p>
        </div>

        <div style={{ border: `1px solid ${COLORS.border}`, borderRadius: 12, background: COLORS.bgCard, overflow: "hidden" }}>
          {/* Toolbar */}
          <div style={{ padding: "12px 20px", borderBottom: `1px solid ${COLORS.border}`, display: "flex", alignItems: "center", gap: 8 }}>
            {["#C05050", "#C09030", "#3A7A52"].map((c, i) => <div key={i} style={{ width: 10, height: 10, borderRadius: "50%", background: c }} />)}
            <span style={{ fontSize: 11, color: COLORS.textDim, fontFamily: FONT_MONO, marginLeft: 8 }}>validaIdeia.io / analisar</span>
          </div>

          <div style={{ padding: "24px 24px 8px" }}>
            <label style={{ fontSize: 12, color: COLORS.textMuted, fontFamily: FONT_MONO, display: "block", marginBottom: 8 }}>
              DESCREVA SUA IDEIA
            </label>
            <textarea
              value={idea}
              onChange={e => setIdea(e.target.value)}
              placeholder="Ex: Um SaaS para personal trainers gerenciarem seus alunos, fichas de treino e pagamentos em um só lugar. O mercado atual usa WhatsApp + planilhas."
              style={{
                width: "100%", minHeight: 120, padding: "14px 16px", borderRadius: 6,
                background: "#0E0E0C", border: `1px solid ${COLORS.border}`,
                color: COLORS.text, fontSize: 14, fontFamily: FONT_BODY, lineHeight: 1.6,
                resize: "vertical", outline: "none", boxSizing: "border-box",
                transition: "border-color 0.2s",
              }}
              onFocus={e => e.target.style.borderColor = COLORS.goldDim}
              onBlur={e => e.target.style.borderColor = COLORS.border}
            />
          </div>

          <div style={{ padding: "16px 24px 24px", display: "flex", alignItems: "center", justifyContent: "space-between", gap: 16, flexWrap: "wrap" }}>
            <div style={{ fontSize: 12, color: COLORS.textDim, fontFamily: FONT_BODY }}>
              {idea.length > 0 ? `${idea.length} caracteres · ` : ""}{idea.length >= 50 ? "✓ Boa descrição" : idea.length > 0 ? "Adicione mais detalhes para análise precisa" : "Descreva o problema, solução e público-alvo"}
            </div>
            <button
              onClick={handleValidate}
              disabled={loading || idea.trim().length < 20}
              style={{
                padding: "11px 28px", borderRadius: 4, cursor: loading || idea.trim().length < 20 ? "not-allowed" : "pointer",
                background: loading || idea.trim().length < 20 ? COLORS.border : COLORS.gold,
                border: "none", color: loading || idea.trim().length < 20 ? COLORS.textDim : "#0A0A08",
                fontSize: 13, fontFamily: FONT_BODY, fontWeight: 600, transition: "all 0.2s", display: "flex", alignItems: "center", gap: 8,
              }}
            >
              {loading ? (
                <>
                  <span style={{ display: "inline-block", width: 12, height: 12, border: `2px solid ${COLORS.textDim}`, borderTopColor: "transparent", borderRadius: "50%", animation: "spin 0.8s linear infinite" }} />
                  Analisando...
                </>
              ) : "Analisar com IA →"}
            </button>
          </div>

          {/* Streaming */}
          {streamText && (
            <div style={{ padding: "0 24px 24px" }}>
              <div style={{ background: "#0E0E0C", borderRadius: 6, padding: "14px 16px", border: `1px solid ${COLORS.border}` }}>
                <div style={{ fontSize: 11, color: COLORS.textDim, fontFamily: FONT_MONO, marginBottom: 8 }}>PROCESSANDO...</div>
                <div style={{ fontSize: 12, color: COLORS.textMuted, fontFamily: FONT_MONO, lineHeight: 1.6, maxHeight: 80, overflow: "hidden" }}>
                  {streamText.slice(-200)}
                  <span style={{ opacity: 0.5, animation: "pulse 1s ease-in-out infinite" }}>▌</span>
                </div>
              </div>
            </div>
          )}
        </div>

        {/* RESULTS */}
        {result && !result.error && (
          <div ref={analysisRef} style={{ marginTop: 24, border: `1px solid ${COLORS.border}`, borderRadius: 12, overflow: "hidden", background: COLORS.bgCard }}>
            {/* Score header */}
            <div style={{ padding: "24px 28px", borderBottom: `1px solid ${COLORS.border}`, display: "flex", alignItems: "center", justifyContent: "space-between", flexWrap: "wrap", gap: 16 }}>
              <div>
                <div style={{ fontSize: 11, color: COLORS.textDim, fontFamily: FONT_MONO, marginBottom: 6 }}>RESULTADO DA ANÁLISE</div>
                <div style={{ fontFamily: FONT_DISPLAY, fontSize: 20, color: COLORS.text, fontStyle: "italic" }}>"{result.verdict}"</div>
              </div>
              <div style={{ textAlign: "center" }}>
                <div style={{ fontFamily: FONT_DISPLAY, fontSize: 52, fontWeight: 700, color: getScoreColor(result.overall), lineHeight: 1, letterSpacing: "-0.03em" }}>
                  {result.overall}
                </div>
                <div style={{ fontSize: 11, color: getScoreColor(result.overall), fontFamily: FONT_MONO, marginTop: 2 }}>
                  {getScoreLabel(result.overall)}
                </div>
              </div>
            </div>

            <div style={{ display: "flex", gap: 0, flexWrap: "wrap" }}>
              {/* Scores */}
              <div style={{ flex: "1 1 280px", padding: "24px 28px", borderRight: `1px solid ${COLORS.border}` }}>
                <div style={{ fontSize: 11, color: COLORS.textDim, fontFamily: FONT_MONO, marginBottom: 16 }}>MÉTRICAS</div>
                {result.scores && ANALYSIS_DIMENSIONS.map(({ key, label }) => (
                  <ScoreBar key={key} label={label} value={result.scores[key] || 50} color={getScoreColor(result.scores[key] || 50)} />
                ))}
              </div>

              {/* Details */}
              <div style={{ flex: "1 1 280px", padding: "24px 28px" }}>
                <div style={{ marginBottom: 20 }}>
                  <div style={{ fontSize: 11, color: COLORS.textDim, fontFamily: FONT_MONO, marginBottom: 8 }}>CLIENTE IDEAL (ICP)</div>
                  <p style={{ fontSize: 13, color: COLORS.textMuted, lineHeight: 1.7, margin: 0 }}>{result.icp}</p>
                </div>
                <div style={{ marginBottom: 20 }}>
                  <div style={{ fontSize: 11, color: COLORS.textDim, fontFamily: FONT_MONO, marginBottom: 8 }}>RISCOS PRINCIPAIS</div>
                  {result.risks.split("\n").filter(r => r.trim()).map((risk, i) => (
                    <div key={i} style={{ display: "flex", gap: 8, alignItems: "flex-start", marginBottom: 6 }}>
                      <span style={{ color: COLORS.redLight, fontSize: 12, flexShrink: 0, lineHeight: "18px" }}>▲</span>
                      <span style={{ fontSize: 12, color: COLORS.textMuted, lineHeight: 1.5 }}>{risk.replace(/^[-•*]\s*/, "")}</span>
                    </div>
                  ))}
                </div>
                <div>
                  <div style={{ fontSize: 11, color: COLORS.textDim, fontFamily: FONT_MONO, marginBottom: 8 }}>PRÓXIMOS PASSOS</div>
                  {result.actions.split("\n").filter(a => a.trim()).map((action, i) => (
                    <div key={i} style={{ display: "flex", gap: 8, alignItems: "flex-start", marginBottom: 6 }}>
                      <span style={{ color: COLORS.gold, fontSize: 11, fontFamily: FONT_MONO, flexShrink: 0, lineHeight: "18px", minWidth: 16 }}>{i + 1}.</span>
                      <span style={{ fontSize: 12, color: COLORS.textMuted, lineHeight: 1.5 }}>{action.replace(/^\d+\.\s*/, "").replace(/^[-•*]\s*/, "")}</span>
                    </div>
                  ))}
                </div>
              </div>
            </div>

            <div style={{ padding: "16px 28px", borderTop: `1px solid ${COLORS.border}`, background: "#0C0C0A", display: "flex", alignItems: "center", justifyContent: "space-between", flexWrap: "wrap", gap: 12 }}>
              <span style={{ fontSize: 12, color: COLORS.textDim, fontFamily: FONT_BODY }}>Análise gerada por IA · não substitui pesquisa de mercado real</span>
              <button onClick={() => { setResult(null); setIdea(""); }} style={{ padding: "7px 16px", borderRadius: 4, background: "transparent", border: `1px solid ${COLORS.border}`, color: COLORS.textMuted, fontSize: 12, fontFamily: FONT_BODY, cursor: "pointer" }}>
                Nova análise
              </button>
            </div>
          </div>
        )}

        {result?.error && (
          <div style={{ marginTop: 16, padding: "16px 20px", background: "#1A0E0E", border: `1px solid ${COLORS.red}`, borderRadius: 8, fontSize: 13, color: COLORS.redLight, fontFamily: FONT_BODY }}>
            {result.error}
          </div>
        )}
      </section>

      {/* HOW IT WORKS */}
      <section id="como" style={{ maxWidth: 960, margin: "0 auto", padding: "60px 24px" }}>
        <div style={{ borderTop: `1px solid ${COLORS.border}`, paddingTop: 60 }}>
          <div style={{ textAlign: "center", marginBottom: 48 }}>
            <h2 style={{ fontFamily: FONT_DISPLAY, fontSize: 36, fontWeight: 600, letterSpacing: "-0.02em", marginBottom: 8 }}>Como funciona</h2>
          </div>
          <div style={{ display: "flex", gap: 24, flexWrap: "wrap" }}>
            {[
              { num: "01", title: "Descreva sua ideia", desc: "Explique o problema que você resolve, para quem e como. Quanto mais contexto, melhor a análise." },
              { num: "02", title: "IA analisa o mercado", desc: "Nossa IA cruza sua ideia com padrões de mercado, concorrentes e tendências para gerar um score real." },
              { num: "03", title: "Receba um plano", desc: "Você obtém métricas de viabilidade, identificação do ICP, riscos e os próximos 3 passos concretos." },
              { num: "04", title: "Valide com dados reais", desc: "Use os insights para criar uma landing page, entrevistar clientes e construir apenas o que faz sentido." },
            ].map((step, i) => (
              <div key={i} style={{ flex: "1 1 180px", display: "flex", gap: 16 }}>
                <div style={{ fontFamily: FONT_MONO, fontSize: 11, color: COLORS.goldDim, fontWeight: 500, paddingTop: 2, flexShrink: 0 }}>{step.num}</div>
                <div>
                  <div style={{ fontSize: 14, fontWeight: 600, color: COLORS.text, marginBottom: 6 }}>{step.title}</div>
                  <div style={{ fontSize: 12, color: COLORS.textMuted, lineHeight: 1.7 }}>{step.desc}</div>
                </div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* TESTIMONIALS */}
      <section style={{ maxWidth: 960, margin: "0 auto", padding: "20px 24px 60px" }}>
        <div style={{ display: "flex", gap: 16, flexWrap: "wrap" }}>
          <TestimonialCard name="Rafael Torres" role="Fundador · FinPDV" text="Economizei 3 meses de desenvolvimento ao descobrir que meu ICP real era diferente do que imaginava. A análise foi cirúrgica." />
          <TestimonialCard name="Camila Braga" role="Produto · Notifica.me" text="Usei o ValidaIdeia antes de qualquer wireframe. O score de monetização me fez pivotar o modelo de pricing antes de lançar." />
          <TestimonialCard name="Diego Fonseca" role="Solo founder" text="A seção de próximos passos virou meu checklist de descoberta. Consegui 12 entrevistas com usuários em uma semana." />
        </div>
      </section>

      {/* PRICING */}
      <section id="precos" style={{ maxWidth: 960, margin: "0 auto", padding: "40px 24px 80px" }}>
        <div style={{ borderTop: `1px solid ${COLORS.border}`, paddingTop: 60, textAlign: "center", marginBottom: 40 }}>
          <h2 style={{ fontFamily: FONT_DISPLAY, fontSize: 36, fontWeight: 600, letterSpacing: "-0.02em", marginBottom: 8 }}>Planos simples</h2>
          <p style={{ fontSize: 14, color: COLORS.textMuted }}>Comece grátis, escale quando precisar</p>
        </div>
        <div style={{ display: "flex", gap: 16, flexWrap: "wrap" }}>
          <PriceCard
            plan="Explorador"
            price={0}
            desc="Para validar sua primeira ideia"
            features={["3 análises por mês", "Score de viabilidade", "ICP básico", "3 próximos passos"]}
            cta="Começar grátis"
            onSelect={setSelectedPlan}
          />
          <PriceCard
            plan="Construtor"
            price={47}
            desc="Para founders em estágio de tração"
            features={["Análises ilimitadas", "Relatório completo em PDF", "Comparação de concorrentes", "Análise de pricing", "Suporte por email"]}
            highlight
            cta="Assinar agora"
            onSelect={setSelectedPlan}
          />
          <PriceCard
            plan="Estúdio"
            price={127}
            desc="Para times e múltiplos projetos"
            features={["Tudo do Construtor", "Até 5 membros", "API access", "Histórico de análises", "Onboarding 1:1"]}
            cta="Falar com vendas"
            onSelect={setSelectedPlan}
          />
        </div>
        {selectedPlan && (
          <div style={{ marginTop: 16, padding: "14px 20px", background: "#13120B", border: `1px solid ${COLORS.goldDim}`, borderRadius: 8, fontSize: 13, color: COLORS.textMuted, fontFamily: FONT_BODY, textAlign: "center" }}>
            Plano <strong style={{ color: COLORS.gold }}>{selectedPlan}</strong> selecionado · Integração com checkout em breve (MVP)
          </div>
        )}
      </section>

      {/* WAITLIST */}
      <section style={{ maxWidth: 960, margin: "0 auto", padding: "0 24px 80px" }}>
        <div style={{ border: `1px solid ${COLORS.border}`, borderRadius: 12, padding: "40px", background: COLORS.bgCard, textAlign: "center" }}>
          <Badge>Acesso Antecipado</Badge>
          <h2 style={{ fontFamily: FONT_DISPLAY, fontSize: 28, fontWeight: 600, letterSpacing: "-0.02em", margin: "16px 0 8px" }}>
            Entre na lista de espera
          </h2>
          <p style={{ fontSize: 14, color: COLORS.textMuted, marginBottom: 24 }}>
            Seja notificado quando lançarmos novos recursos. <strong style={{ color: COLORS.gold }}>{waitlist} pessoas</strong> já estão na fila.
          </p>
          {!joined ? (
            <div style={{ display: "flex", gap: 8, justifyContent: "center", flexWrap: "wrap", maxWidth: 420, margin: "0 auto" }}>
              <input
                type="email"
                value={email}
                onChange={e => setEmail(e.target.value)}
                placeholder="seu@email.com"
                style={{ flex: "1 1 220px", padding: "11px 16px", borderRadius: 4, background: "#0E0E0C", border: `1px solid ${COLORS.border}`, color: COLORS.text, fontSize: 14, fontFamily: FONT_BODY, outline: "none" }}
              />
              <button onClick={handleJoinWaitlist} style={{ padding: "11px 20px", borderRadius: 4, background: COLORS.gold, border: "none", color: "#0A0A08", fontSize: 13, fontFamily: FONT_BODY, fontWeight: 600, cursor: "pointer", whiteSpace: "nowrap" }}>
                Entrar na lista
              </button>
            </div>
          ) : (
            <div style={{ padding: "14px 24px", background: "#0E1A12", border: `1px solid ${COLORS.accentLight}`, borderRadius: 6, display: "inline-block", color: COLORS.accentLight, fontSize: 14, fontFamily: FONT_BODY }}>
              ✓ Você está na lista! Posição #{waitlist}
            </div>
          )}
        </div>
      </section>

      {/* FOOTER */}
      <footer style={{ borderTop: `1px solid ${COLORS.border}`, padding: "24px", textAlign: "center" }}>
        <div style={{ display: "flex", alignItems: "center", justifyContent: "center", gap: 8, marginBottom: 8 }}>
          <div style={{ width: 16, height: 16, borderRadius: 3, background: COLORS.goldDim, display: "flex", alignItems: "center", justifyContent: "center" }}>
            <div style={{ width: 6, height: 6, background: COLORS.bg, borderRadius: 1 }} />
          </div>
          <span style={{ fontFamily: FONT_DISPLAY, fontSize: 13, color: COLORS.textDim }}>ValidaIdeia</span>
        </div>
        <p style={{ fontSize: 11, color: COLORS.textDim, fontFamily: FONT_BODY }}>Construído com Claude · MVP de validação de mercado</p>
      </footer>

      <style>{`
        @keyframes spin { to { transform: rotate(360deg); } }
        @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.3; } }
        * { box-sizing: border-box; }
        ::-webkit-scrollbar { width: 4px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: ${COLORS.border}; border-radius: 2px; }
        textarea::placeholder, input::placeholder { color: ${COLORS.textDim}; }
      `}</style>
    </div>
  );
}
