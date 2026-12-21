
mkdir mcp-course
cd mcp-course
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install fastmcp
mkdir scenario_1

if:cursor is oppened : code fastmcp_calculator.py
OR
New-Item -ItemType File -Path scenario_1\fastmcp_calculator.py

cd fastmcp_calculator.py

Insert this code in cd fastmcp_calculator.py:

from fastmcp import FastMCP

mcp = FastMCP(name="calculator")

@mcp.tool()
def multiply(a: float, b: float) -> float:
    """Multiply two numbers together."""
    return a * b

@mcp.tool(
    name="add",
    description="Add two numbers together.",
    tags={"math", "arithmetic"}
)
def add_numbers(x: float, y: float) -> float:
    """This docstring will be ignored."""
    return x + y

@mcp.tool()
def subtract(a: float, b: float) -> float:
    """Subtract b from a."""
    return a - b

@mcp.tool()
def divide(a: float, b: float) -> float:
    """Divides the first number by the second."""
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b

if __name__ == "__main__":
    mcp.run()

To call MCP Inspector:
If you in Scenario_1 folder:
npx @modelcontextprotocol/inspector "D:\AI\Übungsprojekte\mcp-course\.venv\Scripts\python.exe" fastmcp_calculator.py

If you in mcp-course folder:
npx @modelcontextprotocol/inspector .venv\Scripts\python.exe Scenario_1\fastmcp_calculator.py


