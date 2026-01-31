<script>
    let display = "0";
    let history = "";
    let previousValue = null;
    let operator = null;
    let newNumberStarted = false;

    const handleNumber = (num) => {
        if (display === "0" || newNumberStarted) {
            display = num.toString();
            newNumberStarted = false;
        } else {
            display += num.toString();
        }
    };

    const handleDecimal = () => {
        if (newNumberStarted) {
            display = "0.";
            newNumberStarted = false;
            return;
        }
        if (!display.includes(".")) {
            display += ".";
        }
    };

    const handleOperator = (op) => {
        if (operator && !newNumberStarted) {
            calculate();
        }
        previousValue = parseFloat(display);
        operator = op;
        history = `${previousValue} ${op}`;
        newNumberStarted = true;
    };

    const calculate = () => {
        if (operator === null || newNumberStarted) return;

        const current = parseFloat(display);
        let result = 0;

        switch (operator) {
            case "+":
                result = previousValue + current;
                break;
            case "-":
                result = previousValue - current;
                break;
            case "*":
                result = previousValue * current;
                break;
            case "/":
                result = previousValue / current;
                break;
        }

        display = parseFloat(result.toFixed(8)).toString();
        history = "";
        operator = null;
        previousValue = null;
        newNumberStarted = true;
    };

    const clear = () => {
        display = "0";
        history = "";
        previousValue = null;
        operator = null;
        newNumberStarted = false;
    };

    const clearEntry = () => {
        display = "0";
        newNumberStarted = false;
    };

    const toggleSign = () => {
        display = (parseFloat(display) * -1).toString();
    };

    const percentage = () => {
        display = (parseFloat(display) / 100).toString();
    };
</script>

<div class="calculator-frame">
    <div class="header-title">Calculator</div>
    <div class="calculator">
        <!-- Screen Area -->
        <div class="screen-container">
            <div class="history">{history}</div>
            <div class="display">{display}</div>
        </div>

        <!-- Keypad Area -->
        <div class="keypad">
            <!-- Row 1 -->
            <button on:click={clear} class="btn func red">C</button>
            <button on:click={clearEntry} class="btn func">CE</button>
            <button on:click={percentage} class="btn func">%</button>
            <button on:click={() => handleOperator("/")} class="btn op"
                >÷</button
            >

            <!-- Row 2 -->
            <button on:click={() => handleNumber(7)} class="btn">7</button>
            <button on:click={() => handleNumber(8)} class="btn">8</button>
            <button on:click={() => handleNumber(9)} class="btn">9</button>
            <button on:click={() => handleOperator("*")} class="btn op"
                >×</button
            >

            <!-- Row 3 -->
            <button on:click={() => handleNumber(4)} class="btn">4</button>
            <button on:click={() => handleNumber(5)} class="btn">5</button>
            <button on:click={() => handleNumber(6)} class="btn">6</button>
            <button on:click={() => handleOperator("-")} class="btn op"
                >−</button
            >

            <!-- Row 4 -->
            <button on:click={() => handleNumber(1)} class="btn">1</button>
            <button on:click={() => handleNumber(2)} class="btn">2</button>
            <button on:click={() => handleNumber(3)} class="btn">3</button>
            <button on:click={() => handleOperator("+")} class="btn op"
                >+</button
            >

            <!-- Row 5 -->
            <button on:click={toggleSign} class="btn">±</button>
            <button on:click={() => handleNumber(0)} class="btn">0</button>
            <button on:click={handleDecimal} class="btn">.</button>
            <button on:click={calculate} class="btn equals">=</button>
        </div>
    </div>
</div>

<style>
    /* Main Frame - adds depth and separation from background */
    .calculator-frame {
        background: #1e293b; /* Slate 800 */
        padding: 3px;
        border-radius: 44px;
        box-shadow:
            0 0 0 1px #334155,
            /* Subtle outer ring */ 0 50px 100px -20px rgba(0, 0, 0, 0.7),
            /* Deep shadow */ 0 30px 60px -30px rgba(0, 0, 0, 0.9); /* Sharper shadow */
        width: 380px;
        display: flex;
        flex-direction: column;
        align-items: center;
    }

    .header-title {
        color: #94a3b8;
        font-family: "Inter", sans-serif;
        font-size: 0.9rem;
        font-weight: 600;
        text-transform: uppercase;
        letter-spacing: 2px;
        margin: 10px 0 15px 0;
        opacity: 0.8;
    }

    .calculator {
        background: linear-gradient(180deg, #1e293b 0%, #0f172a 100%);
        border-radius: 40px;
        padding: 30px;
        border: 1px solid rgba(255, 255, 255, 0.05);
        box-shadow: inset 0 1px 1px rgba(255, 255, 255, 0.1);
    }

    /* Screen Styling */
    .screen-container {
        background: #020617; /* Very dark slate, almost black */
        border-radius: 20px;
        padding: 24px 20px;
        margin-bottom: 32px;
        text-align: right;
        box-shadow:
            inset 0 2px 4px rgba(0, 0, 0, 0.5),
            0 1px 1px rgba(255, 255, 255, 0.05);
        border: 1px solid #1e293b;
        position: relative;
        overflow: hidden;
    }

    /* Subtle gloss reflection on screen */
    .screen-container::after {
        content: "";
        position: absolute;
        top: -50%;
        left: -50%;
        width: 200%;
        height: 100%;
        background: linear-gradient(
            transparent,
            rgba(255, 255, 255, 0.02),
            transparent
        );
        transform: rotate(30deg);
        pointer-events: none;
    }

    .history {
        color: #64748b; /* Slate 500 */
        font-family: "JetBrains Mono", monospace;
        font-size: 0.9rem;
        min-height: 1.5rem;
        margin-bottom: 8px;
        letter-spacing: 1px;
    }

    .display {
        color: #e2e8f0; /* Slate 200 */
        font-family: "JetBrains Mono", monospace;
        font-size: 3.2rem;
        font-weight: 500;
        line-height: 1;
        overflow-x: auto;
        white-space: nowrap;
        /* Remove scrollbar */
        scrollbar-width: none;
        -ms-overflow-style: none;
    }
    .display::-webkit-scrollbar {
        display: none;
    }

    .keypad {
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 16px;
    }

    /* Button Base Styles */
    .btn {
        appearance: none;
        border: none;
        outline: none;
        font-family: "Inter", sans-serif;
        font-size: 1.5rem;
        font-weight: 400;
        height: 72px;
        width: 72px;
        border-radius: 24px; /* More rounded */
        cursor: pointer;
        background: #334155; /* Slate 700 */
        color: #f1f5f9;

        /* 3D / Tactile Feel */
        box-shadow:
            0 4px 0 #1e293b,
            /* Side depth */ 0 5px 10px rgba(0, 0, 0, 0.3); /* Drop shadow */

        transition: all 0.15s cubic-bezier(0.4, 0, 0.2, 1);
        position: relative;
        display: flex;
        justify-content: center;
        align-items: center;
        user-select: none;
    }

    /* Interactive States */
    .btn:hover {
        background: #475569; /* Lighter slate on hover */
        transform: translateY(-1px);
        box-shadow:
            0 5px 0 #1e293b,
            0 7px 15px rgba(0, 0, 0, 0.3);
    }

    .btn:active {
        transform: translateY(3px);
        box-shadow:
            0 1px 0 #1e293b,
            inset 0 2px 4px rgba(0, 0, 0, 0.1); /* Inner shadow on press */
    }

    /* Operator Buttons (+ - * /) */
    .btn.op {
        background: #0f172a; /* Slate 900 */
        color: #38bdf8; /* Sky 400 */
        box-shadow:
            0 4px 0 #020617,
            0 5px 10px rgba(0, 0, 0, 0.3);
    }
    .btn.op:hover {
        background: #1e293b;
        color: #7dd3fc;
    }
    .btn.op:active {
        box-shadow: 0 1px 0 #020617;
    }

    /* Function Buttons (C, CE, %) */
    .btn.func {
        background: #0f172a;
        color: #94a3b8; /* Slate 400 */
        font-size: 1.25rem;
        box-shadow:
            0 4px 0 #020617,
            0 5px 10px rgba(0, 0, 0, 0.3);
    }
    .btn.func.red {
        color: #f87171; /* Red 400 for C */
    }
    .btn.func:hover {
        background: #1e293b;
        color: #cbd5e1;
    }
    .btn.func:active {
        box-shadow: 0 1px 0 #020617;
    }

    /* Equals Button */
    .btn.equals {
        background: #ea580c; /* Orange 600 - Standard Pro Calculator Accent */
        color: white;
        font-weight: 600;
        box-shadow:
            0 4px 0 #9a3412,
            /* Darker Orange */ 0 5px 10px rgba(234, 88, 12, 0.4);
    }
    .btn.equals:hover {
        background: #f97316; /* Orange 500 */
        box-shadow:
            0 5px 0 #9a3412,
            0 7px 15px rgba(234, 88, 12, 0.5);
    }
    .btn.equals:active {
        background: #c2410c; /* Orange 700 */
        box-shadow: 0 1px 0 #9a3412;
    }
</style>
