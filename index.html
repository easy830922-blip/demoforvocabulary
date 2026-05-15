import { useState, useEffect } from "react";

// ── Color system matched to real app ──
const TEAL = "#3D8B8B";
const TEAL_LIGHT = "#E8F4F4";
const TEAL_DARK = "#2C6B6B";
const ERROR_RED = "#C0392B";
const BG_CREAM = "#FAF8F5";
const BG_WHITE = "#FFFFFF";
const TEXT_BLACK = "#1A1A1A";
const TEXT_GRAY = "#999999";
const TEXT_MID = "#666666";
const BORDER_LIGHT = "#EEEBE6";
const DUCK_YELLOW = "#F5C842";
const DUCK_ORANGE = "#E8943A";
const BLUE_LINK = "#4A7DC7";
const PROGRESS_BLUE = "#3B6FD4";
const PROGRESS_GRAY = "#E0DDD8";

const FONT = "-apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang TC', 'Microsoft JhengHei', sans-serif";

// ── Dictionary data ──
const DICT = {
  forecasted: { w: "forecasted", ph: "/ˈfɔːrkæstɪd/", pos: "adj.", zh: "預測的；預報的", ex: "The forecasted revenue exceeded our initial estimates." },
  outing: { w: "outing", ph: "/ˈaʊtɪŋ/", pos: "n.", zh: "出遊；郊遊", ex: "The annual company outing was held at a nearby park." },
  originally: { w: "originally", ph: "/əˈrɪdʒɪnəli/", pos: "adv.", zh: "原本地；最初", ex: "The meeting was originally scheduled for Monday." },
  volatile: { w: "volatile", ph: "/ˈvɑːlətəl/", pos: "adj.", zh: "不穩定的；動盪的", ex: "The stock market has been quite volatile this quarter." },
  analysts: { w: "analysts", ph: "/ˈænəlɪsts/", pos: "n.", zh: "分析師（名詞複數）", ex: "Financial analysts predict steady growth for the sector." },
  prospects: { w: "prospects", ph: "/ˈprɑːspekts/", pos: "n.", zh: "前景；展望", ex: "The company's long-term prospects look promising." },
  campaign: { w: "campaign", ph: "/kæmˈpeɪn/", pos: "n.", zh: "活動；運動", ex: "The marketing campaign boosted sales by 30%." },
  despite: { w: "despite", ph: "/dɪˈspaɪt/", pos: "prep.", zh: "儘管；不顧", ex: "Despite the rain, the event continued as planned." },
  remain: { w: "remain", ph: "/rɪˈmeɪn/", pos: "v.", zh: "保持；仍然", ex: "We remain committed to delivering quality products." },
  positive: { w: "positive", ph: "/ˈpɑːzətɪv/", pos: "adj.", zh: "正面的；樂觀的", ex: "Customer feedback has been overwhelmingly positive." },
};

// ── Questions matching real app screenshots ──
const QUESTIONS = [
  {
    part: "Part 5",
    text: "Despite the forecasted poor weather, the company outing is still going to take place on Monday ________ originally planned.",
    zhText: "儘管天氣預報說天氣不好，公司星期一的出遊仍然會________原定計畫舉行。",
    tappableWords: ["despite", "forecasted", "outing", "originally"],
    options: [
      { label: "A", text: "as", zh: "如同、按照", correct: true },
      { label: "B", text: "when", zh: "當……時", correct: false },
      { label: "C", text: "from", zh: "從", correct: false },
      { label: "D", text: "that", zh: "那個", correct: false },
    ],
    explanation: "本句要表達的是儘管預報說天氣不好，公司出遊仍會「如同、按照」原本計畫舉行，因此選擇 (A) as。",
    extraExample: "再提供一個類似的例子參考：Sales increased as expected after the campaign.（行銷活動後，銷售如預期成長。）",
    explanationTappable: ["campaign"],
  },
  {
    part: "Part 5",
    text: "While CS Industries' stock price has been volatile over recent months, ________ remain positive about the company's long-term prospects.",
    zhText: "雖然 CS 工業的股價最近幾個月起伏多變，________對這間公司的長期前景仍保持樂觀。",
    tappableWords: ["volatile", "prospects", "remain", "positive"],
    options: [
      { label: "A", text: "analyze", zh: "分析（動詞現在式；動詞原形）", correct: false },
      { label: "B", text: "analysts", zh: "分析師（名詞複數）", correct: true },
      { label: "C", text: "analytical", zh: "分析的（形容詞）", correct: false },
      { label: "D", text: "analytically", zh: "分析地（副詞）", correct: false },
    ],
    explanation: "While 為連接詞，用來連接兩個子句，但後半段的子句中，僅有一個原形動詞 remain（保持……），缺少了主詞，故選能當作主詞的名詞 (B) analysts（分析師）。",
    extraExample: "",
    explanationTappable: ["remain", "analysts"],
  },
];

// ── Icons ──
function PotIcon({ active }) {
  return (
    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke={active ? TEAL : TEXT_GRAY} strokeWidth="1.8">
      <path d="M5 12h14v7a2 2 0 01-2 2H7a2 2 0 01-2-2v-7z" />
      <path d="M3 12h18" strokeLinecap="round" />
      <path d="M8 12V9m8 3V9" />
      <path d="M12 9V6" />
    </svg>
  );
}
function TimerIcon({ active }) {
  return (
    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke={active ? TEAL : TEXT_GRAY} strokeWidth="1.8">
      <circle cx="12" cy="13" r="8" />
      <path d="M12 9v4l2.5 2.5" strokeLinecap="round" />
      <path d="M10 3h4" strokeLinecap="round" />
    </svg>
  );
}
function WrongBookIcon({ active }) {
  return (
    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke={active ? TEAL : TEXT_GRAY} strokeWidth="1.8">
      <rect x="4" y="4" width="16" height="16" rx="2" />
      <path d="M9 9l6 6M15 9l-6 6" strokeLinecap="round" />
    </svg>
  );
}
function BookIcon({ active }) {
  return (
    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke={active ? TEAL : TEXT_GRAY} strokeWidth="1.8">
      <path d="M4 19.5A2.5 2.5 0 016.5 17H20" />
      <path d="M6.5 2H20v20H6.5A2.5 2.5 0 014 19.5v-15A2.5 2.5 0 016.5 2z" />
      <path d="M8 7h8M8 11h5" strokeLinecap="round" />
    </svg>
  );
}
function GridIcon({ active }) {
  return (
    <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
      {[6,12,18].map(x => [6,12,18].map(y => <circle key={`${x}${y}`} cx={x} cy={y} r="1.5" fill={active ? TEAL : TEXT_GRAY} />))}
    </svg>
  );
}
function StarOutline() {
  return (
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke={TEXT_GRAY} strokeWidth="1.5">
      <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2" />
    </svg>
  );
}
function StarFilled() {
  return (
    <svg width="18" height="18" viewBox="0 0 24 24" fill={DUCK_ORANGE} stroke={DUCK_ORANGE} strokeWidth="1.5">
      <polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2" />
    </svg>
  );
}
function FlagIcon() {
  return (
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke={TEXT_GRAY} strokeWidth="1.5">
      <path d="M4 15s1-1 4-1 5 2 8 2 4-1 4-1V3s-1 1-4 1-5-2-8-2-4 1-4 1z" />
      <line x1="4" y1="22" x2="4" y2="15" />
    </svg>
  );
}
function SpeakerBtn() {
  return (
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke={TEAL} strokeWidth="2" strokeLinecap="round">
      <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5" fill={TEAL_LIGHT} />
      <path d="M15.54 8.46a5 5 0 010 7.07" />
    </svg>
  );
}
function TrashBtn() {
  return (
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke={ERROR_RED} strokeWidth="1.8" strokeLinecap="round">
      <polyline points="3 6 5 6 21 6" />
      <path d="M19 6v14a2 2 0 01-2 2H7a2 2 0 01-2-2V6m3 0V4a2 2 0 012-2h4a2 2 0 012 2v2" />
    </svg>
  );
}

// ── Tappable text ──
function TappableText({ text, words, onTap, style }) {
  const tokens = text.split(/(\s+|(?=[.,;:!?''\u201C\u201D\uFF08\uFF09()])|(?<=[.,;:!?''\u201C\u201D\uFF08\uFF09()]))/g).filter(Boolean);
  return (
    <span style={style}>
      {tokens.map((t, i) => {
        const clean = t.toLowerCase().replace(/[^a-z]/g, "");
        if (words?.includes(clean) && DICT[clean]) {
          return (
            <span key={i} onClick={(e) => { e.stopPropagation(); onTap(clean); }}
              style={{ borderBottom: `2px dashed ${BLUE_LINK}`, color: BLUE_LINK, cursor: "pointer", fontWeight: 600 }}>
              {t}
            </span>
          );
        }
        return <span key={i}>{t}</span>;
      })}
    </span>
  );
}

// ── Bottom Sheet ──
function BottomSheet({ entry, onClose, onSave, isSaved }) {
  const [show, setShow] = useState(false);
  useEffect(() => { requestAnimationFrame(() => setShow(true)); }, []);
  const close = () => { setShow(false); setTimeout(onClose, 280); };
  const speak = () => {
    if ('speechSynthesis' in window) {
      const u = new SpeechSynthesisUtterance(entry.w);
      u.lang = 'en-US'; u.rate = 0.85; speechSynthesis.speak(u);
    }
  };
  return (
    <div style={{ position: "absolute", inset: 0, zIndex: 100 }}>
      <div onClick={close} style={{ position: "absolute", inset: 0, background: "rgba(0,0,0,0.35)", opacity: show ? 1 : 0, transition: "opacity 0.3s" }} />
      <div style={{
        position: "absolute", bottom: 0, left: 0, right: 0, background: BG_WHITE,
        borderRadius: "18px 18px 0 0", padding: "16px 22px 24px",
        transform: show ? "translateY(0)" : "translateY(100%)",
        transition: "transform 0.32s cubic-bezier(0.32,0.72,0,1)",
        boxShadow: "0 -4px 20px rgba(0,0,0,0.1)",
      }}>
        <div style={{ width: 36, height: 4, background: "#DDD", borderRadius: 2, margin: "0 auto 14px" }} />
        <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 4 }}>
          <span style={{ fontSize: 24, fontWeight: 800, color: TEXT_BLACK, fontFamily: "Georgia, serif" }}>{entry.w}</span>
          <button onClick={speak} style={{ background: TEAL_LIGHT, border: "none", borderRadius: "50%", width: 34, height: 34, display: "flex", alignItems: "center", justifyContent: "center", cursor: "pointer" }}>
            <SpeakerBtn />
          </button>
        </div>
        <div style={{ fontSize: 13, color: TEXT_GRAY, fontFamily: "monospace", marginBottom: 6 }}>{entry.ph}</div>
        <div style={{ fontSize: 16, color: TEXT_BLACK, marginBottom: 14, lineHeight: 1.5 }}>
          <span style={{ color: TEAL, fontWeight: 700, marginRight: 6 }}>{entry.pos}</span>{entry.zh}
        </div>
        <div style={{ background: BG_CREAM, borderRadius: 10, padding: "10px 14px", marginBottom: 18, borderLeft: `3px solid ${DUCK_YELLOW}` }}>
          <div style={{ fontSize: 10, color: TEXT_GRAY, fontWeight: 700, letterSpacing: 0.8, marginBottom: 3 }}>EXAMPLE</div>
          <div style={{ fontSize: 13, color: TEXT_MID, lineHeight: 1.6, fontStyle: "italic" }}>"{entry.ex}"</div>
        </div>
        <button onClick={onSave} style={{
          width: "100%", padding: "13px 0",
          background: isSaved ? "#F0F0F0" : TEAL, color: isSaved ? TEXT_GRAY : "#FFF",
          border: "none", borderRadius: 12, fontSize: 15, fontWeight: 700, cursor: "pointer",
          display: "flex", alignItems: "center", justifyContent: "center", gap: 8,
        }}>
          {isSaved ? <StarFilled /> : <span>⭐</span>}
          {isSaved ? "已在單字本中" : "收藏到單字本"}
        </button>
      </div>
    </div>
  );
}

// ── Toast ──
function Toast({ msg }) {
  const [vis, setVis] = useState(false);
  useEffect(() => {
    requestAnimationFrame(() => setVis(true));
    const t = setTimeout(() => setVis(false), 1600);
    return () => clearTimeout(t);
  }, []);
  return (
    <div style={{
      position: "absolute", bottom: 90, left: "50%",
      transform: `translateX(-50%) translateY(${vis ? 0 : 16}px)`,
      background: TEXT_BLACK, color: "#FFF", padding: "9px 22px",
      borderRadius: 22, fontSize: 13, fontWeight: 600,
      opacity: vis ? 1 : 0, transition: "all 0.3s", zIndex: 200,
      boxShadow: "0 4px 14px rgba(0,0,0,0.2)",
    }}>✓ {msg}</div>
  );
}

// ── Quiz View ──
function QuizView({ q, onWordTap, answered, setAnswered, selected, setSelected, showExpl, setShowExpl, qIndex, totalQ, onNext }) {
  const handle = (i) => {
    if (answered) return;
    setSelected(i);
    setAnswered(true);
    setTimeout(() => setShowExpl(true), 500);
  };
  const isCorrect = answered && q.options[selected]?.correct;
  const pct = ((qIndex + (answered ? 1 : 0.5)) / totalQ) * 100;

  return (
    <div style={{ flex: 1, display: "flex", flexDirection: "column", overflow: "hidden" }}>
      {/* Top bar */}
      <div style={{ padding: "8px 16px", display: "flex", alignItems: "center", gap: 10 }}>
        <span style={{ fontSize: 18, color: TEXT_GRAY, cursor: "pointer" }}>✕</span>
        <div style={{ flex: 1, height: 8, background: PROGRESS_GRAY, borderRadius: 4, overflow: "hidden" }}>
          <div style={{ width: `${pct}%`, height: "100%", background: PROGRESS_BLUE, borderRadius: 4, transition: "width 0.5s" }} />
        </div>
        <span style={{ fontSize: 13, fontWeight: 600, color: TEXT_BLACK }}>{q.part}</span>
        {answered && <StarOutline />}
        {answered && <FlagIcon />}
        <div style={{ width: 22, height: 22, borderRadius: "50%", border: `2px solid ${TEAL}`, position: "relative", overflow: "hidden" }}>
          <div style={{ position: "absolute", top: 0, left: 0, width: "50%", height: "100%", background: TEAL }} />
        </div>
      </div>

      {/* Scrollable content */}
      <div style={{ flex: 1, overflowY: "auto", padding: "12px 20px 20px" }}>
        {/* English question text */}
        <p style={{ fontSize: 19, fontWeight: 600, lineHeight: 1.65, color: TEXT_BLACK, margin: "8px 0 0" }}>
          {answered ? (
            <TappableText text={q.text} words={q.tappableWords} onTap={onWordTap} />
          ) : (
            q.text
          )}
        </p>

        {/* Chinese translation after answering */}
        {answered && (
          <p style={{ fontSize: 15, lineHeight: 1.6, color: TEXT_MID, margin: "12px 0 0" }}>{q.zhText}</p>
        )}

        {/* Options */}
        <div style={{ marginTop: 28, display: "flex", flexDirection: "column", gap: 16 }}>
          {q.options.map((opt, i) => {
            let circleBg = "transparent";
            let circleBorder = TEAL;
            let circleTxt = TEAL;
            let check = null;

            if (answered) {
              if (opt.correct) { circleBg = TEAL; circleTxt = "#FFF"; check = "✓"; }
              else if (i === selected) { circleBg = ERROR_RED; circleBorder = ERROR_RED; circleTxt = "#FFF"; check = "✕"; }
              else { circleBorder = "#D0CCC7"; circleTxt = TEXT_GRAY; circleBg = "#F0EDEA"; }
            }

            return (
              <div key={i} onClick={() => handle(i)} style={{
                display: "flex", alignItems: "center", gap: 14, cursor: answered ? "default" : "pointer",
              }}>
                {answered && check && (
                  <div style={{
                    width: 26, height: 26, borderRadius: "50%",
                    background: opt.correct ? TEAL : ERROR_RED, color: "#FFF",
                    display: "flex", alignItems: "center", justifyContent: "center",
                    fontSize: 14, fontWeight: 700, flexShrink: 0,
                  }}>{check}</div>
                )}
                {answered && !check && <div style={{ width: 26, flexShrink: 0 }} />}

                <div style={{
                  width: 44, height: 44, borderRadius: "50%", flexShrink: 0,
                  background: circleBg, border: `2px solid ${circleBorder}`,
                  display: "flex", alignItems: "center", justifyContent: "center",
                  fontSize: 16, fontWeight: 700, color: circleTxt, transition: "all 0.2s",
                }}>{opt.label}</div>

                <div>
                  <div style={{ fontSize: 17, color: TEXT_BLACK, fontWeight: answered && opt.correct ? 700 : 400 }}>{opt.text}</div>
                  {answered && <div style={{ fontSize: 13, color: TEXT_GRAY, marginTop: 1 }}>{opt.zh}</div>}
                </div>
              </div>
            );
          })}
        </div>

        {/* Explanation */}
        {showExpl && (
          <div style={{ marginTop: 24, animation: "fadeUp 0.35s ease" }}>
            <div style={{ display: "flex", alignItems: "center", gap: 8, marginBottom: 8 }}>
              <div style={{
                width: 22, height: 22, borderRadius: "50%", background: TEAL_LIGHT,
                display: "flex", alignItems: "center", justifyContent: "center",
                fontSize: 12, fontWeight: 700, color: TEAL,
              }}>i</div>
              <span style={{ fontSize: 15, fontWeight: 700, color: TEXT_BLACK }}>解說</span>
            </div>
            <p style={{ fontSize: 15, lineHeight: 1.75, color: TEXT_BLACK, margin: 0 }}>
              <TappableText text={q.explanation} words={q.explanationTappable} onTap={onWordTap} />
            </p>
            {q.extraExample && (
              <p style={{ fontSize: 14, lineHeight: 1.7, color: TEAL_DARK, marginTop: 12 }}>
                <TappableText text={q.extraExample} words={q.explanationTappable} onTap={onWordTap} />
              </p>
            )}
            <div style={{ fontSize: 11, color: BLUE_LINK, marginTop: 14, opacity: 0.8 }}>
              💡 點擊藍色底線單字可即時查詢意思
            </div>
          </div>
        )}
      </div>

      {/* Bottom feedback bar */}
      {answered && (
        <div style={{ borderTop: `3px solid ${isCorrect ? TEAL : ERROR_RED}`, padding: "12px 20px 14px", background: BG_WHITE }}>
          <div style={{ fontSize: 15, color: TEXT_BLACK, marginBottom: 10 }}>
            {isCorrect ? "耶！答對了！👏🏽" : "呱呱！答錯囉！"}
          </div>
          <button onClick={onNext} style={{
            width: "100%", padding: "15px 0",
            background: isCorrect ? TEAL : ERROR_RED,
            color: "#FFF", border: "none", borderRadius: 14,
            fontSize: 17, fontWeight: 700, cursor: "pointer",
          }}>下一題</button>
        </div>
      )}
    </div>
  );
}

// ── Wordbook View ──
function WordbookView({ saved, onRemove, onTap }) {
  if (saved.length === 0) {
    return (
      <div style={{ flex: 1, display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", padding: 40 }}>
        <div style={{ fontSize: 52, marginBottom: 12 }}>🐤</div>
        <p style={{ fontSize: 16, fontWeight: 600, color: TEXT_BLACK, margin: "0 0 6px" }}>單字本還是空的呢！</p>
        <p style={{ fontSize: 13, color: TEXT_GRAY, lineHeight: 1.6, textAlign: "center" }}>刷題時點擊不熟悉的單字，<br />就能收藏到這裡喔～</p>
      </div>
    );
  }
  return (
    <div style={{ flex: 1, overflowY: "auto", padding: "12px 16px" }}>
      <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 12, padding: "0 4px" }}>
        <span style={{ fontSize: 13, color: TEXT_GRAY }}>共 {saved.length} 個單字</span>
        <span style={{ fontSize: 12, color: TEXT_GRAY }}>依收藏時間排序 ▾</span>
      </div>
      {saved.map((s) => {
        const e = DICT[s.word];
        if (!e) return null;
        return (
          <div key={s.word} onClick={() => onTap(s.word)} style={{
            background: BG_WHITE, borderRadius: 12, padding: "14px 16px", marginBottom: 10,
            border: `1px solid ${BORDER_LIGHT}`, cursor: "pointer", display: "flex", alignItems: "center",
          }}>
            <div style={{ flex: 1 }}>
              <div style={{ display: "flex", alignItems: "baseline", gap: 8 }}>
                <span style={{ fontSize: 16, fontWeight: 700, color: TEXT_BLACK }}>{e.w}</span>
                <span style={{ fontSize: 11, color: TEAL, fontWeight: 600 }}>{e.pos}</span>
              </div>
              <div style={{ fontSize: 13, color: TEXT_MID, marginTop: 2 }}>{e.zh}</div>
              <div style={{ fontSize: 10, color: "#CCC", marginTop: 3 }}>收藏於 {s.date}</div>
            </div>
            <button onClick={(ev) => { ev.stopPropagation(); onRemove(s.word); }} style={{ background: "transparent", border: "none", cursor: "pointer", padding: 6 }}>
              <TrashBtn />
            </button>
          </div>
        );
      })}
    </div>
  );
}

// ── Main ──
export default function App() {
  const [tab, setTab] = useState("quiz");
  const [qIdx, setQIdx] = useState(0);
  const [lookup, setLookup] = useState(null);
  const [saved, setSaved] = useState([]);
  const [toast, setToast] = useState(null);
  const [answered, setAnswered] = useState(false);
  const [selected, setSelected] = useState(null);
  const [showExpl, setShowExpl] = useState(false);

  const q = QUESTIONS[qIdx];
  const hasSaved = (w) => saved.some((s) => s.word === w);

  const handleSave = () => {
    if (!lookup || hasSaved(lookup)) return;
    const d = new Date();
    setSaved((p) => [{ word: lookup, date: `${d.getMonth() + 1}/${d.getDate()}` }, ...p]);
    setToast("已加入單字本");
    setTimeout(() => setToast(null), 2000);
  };

  const handleRemove = (w) => {
    setSaved((p) => p.filter((s) => s.word !== w));
    setToast("已從單字本移除");
    setTimeout(() => setToast(null), 2000);
  };

  const handleNext = () => {
    const next = (qIdx + 1) % QUESTIONS.length;
    setQIdx(next);
    setAnswered(false);
    setSelected(null);
    setShowExpl(false);
  };

  const tabs = [
    { key: "quiz", label: "刷題", Icon: PotIcon },
    { key: "mock", label: "模擬考", Icon: TimerIcon },
    { key: "wrong", label: "錯題本", Icon: WrongBookIcon },
    { key: "wordbook", label: "單字本", Icon: BookIcon },
    { key: "more", label: "更多", Icon: GridIcon },
  ];

  return (
    <div style={{
      width: "100%", maxWidth: 393, margin: "0 auto",
      height: "min(852px, 96vh)",
      background: BG_CREAM, borderRadius: 24, overflow: "hidden",
      position: "relative", display: "flex", flexDirection: "column",
      boxShadow: "0 8px 40px rgba(0,0,0,0.12)", fontFamily: FONT,
      border: `1px solid ${BORDER_LIGHT}`,
    }}>
      <style>{`
        @keyframes fadeUp { from { opacity:0; transform:translateY(8px); } to { opacity:1; transform:translateY(0); } }
        *{box-sizing:border-box} ::-webkit-scrollbar{width:0}
      `}</style>

      {/* Status bar */}
      <div style={{ padding: "8px 20px 0", display: "flex", justifyContent: "space-between", fontSize: 13, fontWeight: 600, color: TEXT_BLACK }}>
        <span>10:57</span>
        <span style={{ fontSize: 11 }}>●●● 4G 🔋</span>
      </div>

      {/* Page header for wordbook */}
      {tab === "wordbook" && (
        <div style={{ padding: "10px 20px 12px", textAlign: "center", borderBottom: `1px solid ${BORDER_LIGHT}` }}>
          <span style={{ fontSize: 17, fontWeight: 700, color: TEXT_BLACK }}>單字本</span>
        </div>
      )}

      {/* Content */}
      {tab === "quiz" ? (
        <QuizView
          q={q} qIndex={qIdx} totalQ={QUESTIONS.length}
          onWordTap={setLookup}
          answered={answered} setAnswered={setAnswered}
          selected={selected} setSelected={setSelected}
          showExpl={showExpl} setShowExpl={setShowExpl}
          onNext={handleNext}
        />
      ) : tab === "wordbook" ? (
        <WordbookView saved={saved} onRemove={handleRemove} onTap={setLookup} />
      ) : (
        <div style={{ flex: 1, display: "flex", alignItems: "center", justifyContent: "center", color: TEXT_GRAY, fontSize: 14 }}>
          {tab === "mock" ? "模擬考頁面" : tab === "wrong" ? "錯題本頁面" : "更多功能"}
        </div>
      )}

      {/* Tab Bar — 5 tabs matching real app */}
      <div style={{
        display: "flex", borderTop: `1px solid ${BORDER_LIGHT}`,
        background: BG_WHITE, padding: "6px 0 10px",
      }}>
        {tabs.map((t) => {
          const active = tab === t.key;
          const clickable = t.key === "quiz" || t.key === "wordbook";
          return (
            <button key={t.key} onClick={() => clickable && setTab(t.key)} style={{
              flex: 1, display: "flex", flexDirection: "column", alignItems: "center", gap: 2,
              background: "transparent", border: "none",
              cursor: clickable ? "pointer" : "default",
              color: active ? TEAL : TEXT_GRAY,
              fontSize: 10, fontWeight: active ? 700 : 400,
              opacity: clickable ? 1 : 0.45, padding: "2px 0", position: "relative",
            }}>
              <t.Icon active={active} />
              {t.label}
              {t.key === "wordbook" && saved.length > 0 && (
                <span style={{
                  position: "absolute", top: -2, right: "calc(50% - 20px)",
                  background: ERROR_RED, color: "#FFF", fontSize: 9,
                  fontWeight: 700, minWidth: 16, height: 16, borderRadius: 8,
                  display: "flex", alignItems: "center", justifyContent: "center", padding: "0 4px",
                }}>{saved.length}</span>
              )}
            </button>
          );
        })}
      </div>

      {/* Bottom Sheet */}
      {lookup && DICT[lookup] && (
        <BottomSheet entry={DICT[lookup]} onClose={() => setLookup(null)} onSave={handleSave} isSaved={hasSaved(lookup)} />
      )}

      {/* Toast */}
      {toast && <Toast msg={toast} />}
    </div>
  );
}
