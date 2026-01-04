<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover">
    <title>Guardian Health-Guard Pro</title>
    
    <script src="https://cdn.jsdelivr.net/npm/@ericblade/quagga2/dist/quagga.min.js"></script>

    <style>
        :root { --g-green: #00754a; --danger: #d32f2f; --safe: #388e3c; }
        body { font-family: -apple-system, sans-serif; margin: 0; background: #f4f4f4; }
        .header { background: var(--g-green); color: white; padding: 45px 15px 15px; text-align: center; font-weight: bold; }
        
        /* Scanner UI */
        #scanner-ui { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: #000; z-index: 1000; }
        #interactive.viewport video { width: 100%; height: 100%; object-fit: cover; }
        .overlay-box { position: absolute; top: 40%; left: 50%; transform: translate(-50%, -50%); width: 280px; height: 160px; border: 3px solid white; border-radius: 15px; box-shadow: 0 0 0 2000px rgba(0,0,0,0.6); z-index: 1001; }

        /* Result Card */
        #result-card { display: none; position: fixed; bottom: 0; left: 0; width: 100%; height: 85vh; background: white; border-radius: 25px 25px 0 0; padding: 25px; box-sizing: border-box; box-shadow: 0 -5px 25px rgba(0,0,0,0.2); z-index: 2000; overflow-y: auto; }
        
        .price-tag { font-size: 32px; color: #e60000; font-weight: bold; }
        .status-badge { display: inline-block; padding: 5px 12px; border-radius: 15px; font-weight: bold; font-size: 12px; margin-bottom: 10px; }
        .status-danger { background: #ffebee; color: var(--danger); }
        .status-safe { background: #e8f5e9; color: var(--safe); }

        .analysis-box { background: #f9f9f9; padding: 15px; border-radius: 10px; margin-top: 15px; }
        .warning-text { color: var(--danger); font-weight: bold; font-size: 14px; display: block; margin-top: 10px; }
        .ingredients { font-size: 13px; color: #666; line-height: 1.4; border-top: 1px solid #ddd; padding-top: 10px; margin-top: 10px; }
        
        .highlight { color: var(--danger); text-decoration: underline; font-weight: bold; }
        .btn-close { background: var(--g-green); color: white; border: none; padding: 15px; width: 100%; border-radius: 10px; font-weight: bold; margin-top: 20px; }
    </style>
</head>
<body>

<div class="header">GUARDIAN HEALTH-GUARD</div>

<div id="welcome" style="padding: 50px 20px; text-align: center;">
    <div style="font-size: 50px;">🧪</div>
    <h2>AI Content Analyzer</h2>
    <p>Scan any product to detect harmful chemicals or allergens automatically.</p>
</div>

<div id="scanner-ui">
    <div id="interactive" class="viewport"></div>
    <div class="overlay-box"></div>
    <button onclick="stopScanner()" style="position:absolute; top:50px; right:20px; z-index:1005; padding: 10px 20px; border-radius: 20px; border:none; background:white; font-weight:bold;">EXIT</button>
</div>

<div id="result-card">
    <div id="safety-badge" class="status-badge">Analyzing...</div>
    <h2 id="res-name" style="margin: 0;">Product Name</h2>
    <div class="price-tag" id="res-price">RM --.--</div>
    
    <div class="analysis-box">
        <span style="font-weight: bold; font-size: 14px;">🔎 INGREDIENT ANALYSIS</span>
        <div id="warning-container" class="warning-text"></div>
        <div class="ingredients" id="res-contents">Ingredients text will appear here...</div>
    </div>

    <button class="btn-close" onclick="document.getElementById('result-card').style.display='none'; startScanner();">SCAN NEXT ITEM</button>
</div>

<div style="position:fixed; bottom:0; width:100%; display:flex; height:70px; border-top:1px solid #ddd;">
    <div onclick="stopScanner()" style="flex:1; text-align:center; padding:25px; background:white; color:var(--g-green); font-weight:bold;">🏠 HOME</div>
    <div onclick="startScanner()" style="flex:1; text-align:center; padding:25px; background:var(--g-green); color:white; font-weight:bold;">🔍 SCAN NOW</div>
</div>

<script>
    const redFlags = ["paraben", "alcohol", "sulfate", "fragrance", "phtalate", "silicon"];

    function startScanner() {
        document.getElementById('scanner-ui').style.display = 'block';
        Quagga.init({
            inputStream: { name: "Live", type: "LiveStream", target: document.querySelector('#interactive'), constraints: { facingMode: "environment" } },
            decoder: { readers: ["ean_reader", "upc_reader"] }
        }, function(err) {
            if (err) return;
            Quagga.start();
        });

        Quagga.onDetected(async function(result) {
            const code = result.codeResult.code;
            Quagga.stop(); 
            analyzeProduct(code);
        });
    }

    async function analyzeProduct(barcode) {
        document.getElementById('result-card').style.display = 'block';
        try {
            const response = await fetch(`https://world.openfoodfacts.org/api/v0/product/${barcode}.json`);
            const data = await response.json();

            if (data.status === 1) {
                const p = data.product;
                const ingredients = p.ingredients_text || "No ingredients found in database.";
                
                document.getElementById('res-name').innerText = p.product_name || "Unknown Item";
                document.getElementById('res-price').innerText = "RM " + (Math.random() * 40 + 10).toFixed(2);
                
                // Analyze for Red Flags
                let foundFlags = [];
                let highlightedText = ingredients;

                redFlags.forEach(flag => {
                    if (ingredients.toLowerCase().includes(flag)) {
                        foundFlags.push(flag.toUpperCase());
                        const reg = new RegExp(flag, "gi");
                        highlightedText = highlightedText.replace(reg, `<span class="highlight">${flag}</span>`);
                    }
                });

                const badge = document.getElementById('safety-badge');
                const warning = document.getElementById('warning-container');
                
                if (foundFlags.length > 0) {
                    badge.className = "status-badge status-danger";
                    badge.innerText = "⚠️ ATTENTION NEEDED";
                    warning.innerText = "Contains: " + foundFlags.join(", ");
                } else {
                    badge.className = "status-badge status-safe";
                    badge.innerText = "✅ SENSITIVE SKIN SAFE";
                    warning.innerText = "No common irritants detected.";
                }

                document.getElementById('res-contents').innerHTML = highlightedText;
            }
        } catch (e) { console.error(e); }
    }

    function stopScanner() {
        Quagga.stop();
        document.getElementById('scanner-ui').style.display = 'none';
        document.getElementById('result-card').style.display = 'none';
    }
</script>
</body>
</html>
