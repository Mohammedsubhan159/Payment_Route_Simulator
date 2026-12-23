Optimal Cross-Border Payment Routing (26ECSC202)

A multi-constraint cross-border payment routing engine modeled as a directed weighted multigraph \(G = (V, E)\) in C++17, accompanied by an interactive web simulator and validation reports.

Key Features

• Modified Dijkstra / Label-Setting Search: Maximizes final received currency value (evaluated uniformly in INR mid-market equivalent) subject to settlement deadline (\(T\)) and channel liquidity caps (\(L\)).
• Bellman-Ford Arbitrage Detection: Transforms effective exchange multipliers \(r(1 - p)\) into negative log weights \(-\ln(r(1 - p))\) to verify that no risk-free arbitrage loops exist in the network.
• Dynamic Channel Rerouting: Recomputes optimal fallback paths automatically when active payment corridors fail mid-transfer.

How to Compile & Run (C++17)

bash
g++ -std=c++17 -O2 cpp/payment_router.cpp -o payment_router
./payment_router
Use code with caution.

Validated Test Cases (INR \(\rightarrow \) EUR)


Test Case	Scenario	Input	Output	Route
TC1
	Normal routing	₹1,00,000, \(T = 24\text{ h}\)	987.40 EUR (6.00 h)	INR -> AED -> EUR
TC2
	Tight deadline	₹1,00,000, \(T = 3\text{ h}\)	968.03 EUR (0.50 h)	INR -> EUR (instant)
TC3
	Deadline too short	₹1,00,000, \(T = 0.25\text{ h}\)	No route found	—
TC4
	Channel failure (INR->AED)	₹1,00,000, \(T = 24\text{ h}\)	975.25 EUR (12.00 h)	INR -> EUR (bank)
TC5
	Arbitrage check	Active graph	None	—
TC6
	Liquidity cap boundary	₹50,000, \(T = 24\text{ h}\)	499.33 EUR (2.00 h)	INR -> GBP -> EUR

Validated Test Cases (INR →right arrow→⁠ EUR)Export to Sheets

Repository Structure

• cpp/payment_router.cpp — Core C++17 graph routing, arbitrage detection, and test suite.
• simulator/ — Interactive HTML/CSS/JS payment route visualizer.
• docs/ — Stage 1 algorithmic design and Stage 2 validation presentations.
