<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Blockchain OP_RETURN Phrase Sequence Viewer</title>
<style>
body { font-family: Inter, sans-serif; background:#f0f2f5; padding:20px; }
h1 { color:#0b1220; }
textarea { width:100%; height:80px; margin-bottom:10px; font-family: monospace; }
button, select, input { padding:10px 15px; border-radius:8px; background:#06b6d4; color:#fff; border:none; cursor:pointer; margin-right:10px; margin-bottom:10px; }
button:hover, select:hover, input:hover { background:#0da5bc; }
.results { background:#fff; padding:10px; border-radius:6px; max-height:600px; overflow:auto; white-space: pre-wrap; }
.progress-container { width:100%; background:#ddd; border-radius:6px; margin-bottom:10px; height:20px; }
.progress-bar { width:0%; height:100%; background:#06b6d4; border-radius:6px; }
.full { color: green; font-weight:bold; }
.partial { color: orange; font-weight:bold; }
.txid-link { color: #0b61a4; text-decoration: underline; cursor: pointer; margin-right:5px; }
.sequence { border-left:3px solid #06b6d4; margin-left:10px; padding-left:10px; margin-bottom:15px; }
.op-return-preview { background:#e1f5fe; padding:5px 10px; border-radius:4px; margin-top:5px; font-family: monospace; display:none; }
.tx-block { margin-bottom:5px; }
</style>
</head>
<body>

<h1>Blockchain OP_RETURN Phrase Sequence Viewer</h1>

<p>Enter your phrase to search and view sequences of TXs reconstructing it across Bitcoin & Dogecoin.</p>
<textarea id="phrase">As long as they are happy I am too. I love my little family — Felicia Ann Kelley</textarea>
<div class="progress-container"><div class="progress-bar" id="progressBar"></div></div>
<button id="searchBtn">Search</button>

<h3>Filters:</h3>
<select id="chainFilter">
  <option value="all">All Blockchains</option>
  <option value="bitcoin">Bitcoin</option>
  <option value="dogecoin">Dogecoin</option>
</select>
<select id="statusFilter">
  <option value="all">All Status</option>
  <option value="full">Full</option>
  <option value="partial">Partial</option>
</select>
<input type="number" id="blockMin" placeholder="Min Block" style="width:100px;">
<input type="number" id="blockMax" placeholder="Max Block" style="width:100px;">
<button id="applyFilters">Apply Filters</button>

<h2>Results</h2>
<div id="results" class="results">No results yet...</div>

<script>
let finalResults = {dogecoin:[], bitcoin:[]};

async function phraseToHex(str){
    let encoder = new TextEncoder();
    let bytes = encoder.encode(str);
    return Array.from(bytes).map(b=>b.toString(16).padStart(2,'0')).join('');
}

function splitChunks(hex, maxLen=160){
    let chunks = [];
    for(let i=0;i<hex.length;i+=maxLen){
        chunks.push(hex.slice(i,i+maxLen));
    }
    return chunks;
}

async function searchChunk(chunk, chain){
    let url = `https://api.blockchair.com/${chain}/transactions?q=script_hex(${chunk})`;
    try {
        let resp = await fetch(url);
        if(!resp.ok) throw new Error(resp.statusText);
        let data = await resp.json();
        return data.data.map(tx => ({
            hash: tx.transaction.hash,
            block: tx.transaction.block_id,
            time: tx.transaction.time,
            value: tx.transaction.output_total / 1e8,
            address: tx.transaction.recipient,
            hex: chunk
        }));
    } catch(e){
        console.error(`Error searching ${chain}:`, e);
        return [];
    }
}

function createTxLink(chain, txid){
    let url = `https://blockchair.com/${chain}/transaction/${txid}`;
    return `<a href="${url}" target="_blank" class="txid-link">${txid}</a>`;
}

function renderResults(filterChain='all', filterStatus='all', minBlock=null, maxBlock=null){
    let resultsEl = document.getElementById('results');
    resultsEl.innerHTML = '';
    let chains = filterChain==='all'?['dogecoin','bitcoin']:[filterChain];

    chains.forEach(chain=>{
        finalResults[chain].forEach(match=>{
            if((filterStatus==='all' || match.status===filterStatus) &&
               (minBlock===null || match.txs.some(tx=>tx.block>=minBlock)) &&
               (maxBlock===null || match.txs.some(tx=>tx.block<=maxBlock))
            ){
                let seqDiv = document.createElement('div');
                seqDiv.className = 'sequence';
                seqDiv.innerHTML = `<strong>${chain.toUpperCase()} - ${match.status.toUpperCase()} PHRASE SEQUENCE</strong>\nFull reconstructed phrase: ${match.fullPhrase || '[N/A]'}\n`;
                match.txs.forEach((tx, idx)=>{
                    let txDiv = document.createElement('div');
                    txDiv.className = 'tx-block';
                    let chunkDecoded = '';
                    try{
                        chunkDecoded = decodeURIComponent(escape(tx.hex.match(/.{1,2}/g).map(h=>String.fromCharCode(parseInt(h,16))).join('')));
                    }catch(e){
                        chunkDecoded = '[Invalid UTF-8]';
                    }
                    txDiv.innerHTML = `TXID: ${createTxLink(chain, tx.hash)} | Block: ${tx.block} | Value: ${tx.value} ${chain.toUpperCase()} | Address: ${tx.address}<br>
                    Chunk [${idx+1}]: ${chunkDecoded}<br>
                    <button onclick="this.nextElementSibling.style.display=(this.nextElementSibling.style.display==='none'?'block':'none')">Preview OP_RETURN Hex</button>
                    <div class="op-return-preview">${tx.hex}</div>
                    `;
                    seqDiv.appendChild(txDiv);
                    if(idx<match.txs.length-1){
                        let arrow = document.createElement('div');
                        arrow.style.textAlign='center';
                        arrow.innerHTML='⬇️'; 
                        seqDiv.appendChild(arrow);
                    }
                });
                resultsEl.appendChild(seqDiv);
            }
        });
    });
}

document.getElementById('searchBtn').addEventListener('click', async ()=>{
    let phrase = document.getElementById('phrase').value.trim();
    if(!phrase) return alert("Enter a phrase first!");

    let resultsEl = document.getElementById('results');
    let progressBar = document.getElementById('progressBar');
    resultsEl.innerHTML = "Searching... please wait.";
    progressBar.style.width = '0%';

    let hex = await phraseToHex(phrase);
    let chunks = splitChunks(hex);
    let totalTasks = chunks.length * 2;
    let completedTasks = 0;
    finalResults = {dogecoin:[], bitcoin:[]};
    let chains = ['dogecoin','bitcoin'];
    let txidMap = {dogecoin:{}, bitcoin:{}};

    for(let chain of chains){
        for(let i=0;i<chunks.length;i++){
            let txs = await searchChunk(chunks[i], chain);
            for(let tx of txs){
                if(!txidMap[chain][tx.hash]) txidMap[chain][tx.hash]=[];
                txidMap[chain][tx.hash].push({index:i,...tx});
            }
            completedTasks++;
            progressBar.style.width = `${Math.round(completedTasks/totalTasks*100)}%`;
            await new Promise(r=>setTimeout(r,200));
        }

        let usedChunks = new Set();
        let sortedTxs = Object.values(txidMap[chain]).flat().sort((a,b)=>a.index-b.index);
        let current = [];
        for(let tx of sortedTxs){
            if(!usedChunks.has(tx.index)){
                current.push(tx);
                usedChunks.add(tx.index);
            }
        }
        if(current.length>0){
            let status = current.length === chunks.length ? 'full' : 'partial';
            finalResults[chain].push({
                status,
                fullPhrase: phrase,
                txs: current
            });
        }
    }

    renderResults();
});

// Apply Filters
document.getElementById('applyFilters').addEventListener('click', ()=>{
    let chain = document.getElementById('chainFilter').value;
    let status = document.getElementById('statusFilter').value;
    let minBlock = document.getElementById('blockMin').value?parseInt(document.getElementById('blockMin').value):null;
    let maxBlock = document.getElementById('blockMax').value?parseInt(document.getElementById('blockMax').value):null;
    renderResults(chain,status,minBlock,maxBlock);
});
</script>

</body>
</html>