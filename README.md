# Daily-signal-
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Auto Best Pair Signal</title>
<style>
body{margin:0;font-family:Arial;background:#020617;color:#fff;text-align:center}
header{padding:14px;font-size:18px;font-weight:bold}
.signal{margin:18px;padding:28px;border-radius:16px;font-size:34px;font-weight:bold}
.buy{background:#16a34a}.sell{background:#dc2626}.wait{background:#334155}
.meta{font-size:14px;opacity:.85}
.badge{font-size:16px;margin-top:6px}
</style>
</head>
<body>

<header>🤖 AUTO BEST PAIR SYSTEM</header>

<div class="badge" id="pairName">Scanning pairs…</div>
<div id="signal" class="signal wait">WAIT</div>
<div class="meta">Entry: Next 1-Minute Candle</div>

<script>
// ---------- Helpers ----------
function EMA(values, period){
  const k = 2/(period+1);
  let ema = values[0];
  for(let i=1;i<values.length;i++) ema = values[i]*k + ema*(1-k);
  return ema;
}
function RSI(values, period=14){
  let gains=0, losses=0;
  for(let i=1;i<=period;i++){
    const d = values[i]-values[i-1];
    if(d>=0) gains+=d; else losses-=d;
  }
  let rs = gains/Math.max(1,losses);
  let rsi = 100 - (100/(1+rs));
  for(let i=period+1;i<values.length;i++){
    const d = values[i]-values[i-1];
    const g = d>0?d:0, l = d<0?-d:0;
    gains=(gains*(period-1)+g)/period;
    losses=(losses*(period-1)+l)/period;
    rs=gains/Math.max(1,losses);
    rsi=100-(100/(1+rs));
  }
  return rsi;
}

async function fetchCloses(symbol){
  const r = await fetch(`https://api.binance.com/api/v3/klines?symbol=${symbol}&interval=1m&limit=120`);
  const d = await r.json();
  return d.map(x=>Number(x[4]));
}

// ---------- AUTO BEST SELECTOR ----------
const PAIRS = ["BTCUSDT","ETHUSDT","BNBUSDT"];

async function analyzePair(symbol){
  const c = await fetchCloses(symbol);
  const price = c[c.length-1];
  const ema5 = EMA(c.slice(-6),5);
  const ema20 = EMA(c.slice(-21),20);
  const ema50 = EMA(c.slice(-51),50);
  const rsi = RSI(c.slice(-16),14);

  let score = 0;

  // Trend
  if(price>ema50 || price<ema50) score+=30;

  // EMA momentum
  const gap = Math.abs(ema5-ema20)/price;
  if(gap>0.0005) score+=30;

  // RSI health
  if((rsi>35 && rsi<60) || (rsi>40 && rsi<65)) score+=30;

  // Sideway penalty
  if(rsi>45 && rsi<55) score-=40;

  return {symbol, score, price, ema5, ema20, ema50, rsi};
}

function show(signal){
  const box=document.getElementById("signal");
  box.className="signal "+(signal.includes("BUY")?"buy":signal.includes("SELL")?"sell":"wait");
  box.innerText=signal;
}

async function run(){
  let best=null;
  for(const p of PAIRS){
    const r = await analyzePair(p);
    if(!best || r.score>best.score) best=r;
  }

  document.getElementById("pairName").innerText = "Best Pair: "+best.symbol;

  // Final signal
  if(best.price>best.ema50 && best.ema5>best.ema20 && best.rsi>35 && best.rsi<60){
    show("BUY ↑");
  }else if(best.price<best.ema50 && best.ema5<best.ema20 && best.rsi>40 && best.rsi<65){
    show("SELL ↓");
  }else{
    show("WAIT");
  }
}

// Run every 15 sec
run();
setInterval(run,15000);
</script>

</body>
</html>
