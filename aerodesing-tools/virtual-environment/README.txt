================================================================
 AERODESIGN TOOLS - AeroSandbox virtual environment
 Folder: C:\JLVO\00 Repos\The-thermal-repository\aerodesing-tools\virtual-environment
================================================================

WHAT THIS IS
------------
An isolated Python environment (.venv) with AeroSandbox installed.
It does not touch the main Python installation or other projects.


FOLDER LAYOUT
-------------
virtual-environment\
  .venv\              The environment (interpreter + libraries). DO NOT edit,
                      move or rename it. Not uploaded to git.
  notebooks\          Jupyter notebooks (.ipynb)
  scripts\            Python scripts (.py)
  requirements.txt    List of libraries and versions (the "recipe")
  .gitignore          Tells git to ignore .venv\
  README.txt          This file

Work ONLY in notebooks\ and scripts\ (or new folders next to .venv),
never inside .venv\.


================================================================
 1. DAILY USE
================================================================

Open PowerShell and go to the folder:

    cd "C:\JLVO\00 Repos\The-thermal-repository\aerodesing-tools\virtual-environment"

Activate the environment (prompt shows "(.venv)"):

    .venv\Scripts\activate

Run a script:

    python scripts\my_script.py

Deactivate when done:

    deactivate


If activation fails with "la ejecucion de scripts esta deshabilitada":

    Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

  If that is blocked (company PC), use it only for the current window:

    Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

  Or skip activation and call the environment's Python directly:

    .venv\Scripts\python.exe scripts\my_script.py


================================================================
 2. VS CODE / JUPYTER
================================================================

Open the folder in VS Code:

    code .

Scripts:   Ctrl+Shift+P -> "Python: Select Interpreter" -> choose .venv
Notebooks: select the kernel "Python (AeroSandbox)" (top right)

The kernel was registered once with:

    python -m ipykernel install --user --name aerosandbox --display-name "Python (AeroSandbox)"

OR

Select interpreter path -> 

Option A: give it the path by hand (fastest)

When the menu for selecting an interpreter show up, choose "Enter interpreter path..." and paste:

C:\JLVO\00 Repos\The-thermal-repository\aerodesing-tools\virtual-environment\.venv\Scripts\python.exe


================================================================
 3. INSTALLING MORE LIBRARIES
================================================================

With the environment ACTIVE:

    python -m pip install library_name

Then update the recipe:

    python -m pip freeze > requirements.txt

Note: in PowerShell put brackets in quotes, e.g. "aerosandbox[full]"


================================================================
 4. GIT
================================================================

.venv\ is ignored by git (.gitignore contains the line: .venv/).
Upload code + requirements.txt, never the environment.

Check with:

    git status        (.venv must NOT appear)


================================================================
 5. REBUILD THE ENVIRONMENT (new PC, or .venv broken/moved)
================================================================

    cd "<project folder>"
    python -m venv .venv
    .venv\Scripts\activate
    python -m pip install --upgrade pip
    python -m pip install -r requirements.txt
    python -m ipykernel install --user --name aerosandbox --display-name "Python (AeroSandbox)"

If the folder is moved or renamed, .venv breaks: delete it and rebuild.


================================================================
 6. AEROSANDBOX QUICK START
================================================================

Check the install:

    python -c "import aerosandbox as asb; print(asb.__version__)"

Basic imports (use AeroSandbox's numpy so the optimizer can
differentiate through your equations):

    import aerosandbox as asb
    import aerosandbox.numpy as np

--- 6.1 Airfoil polar (NeuralFoil) ---

    af = asb.Airfoil("naca0012")
    aero = af.get_aero_from_neuralfoil(alpha=5, Re=1e6)
    print(aero["CL"], aero["CD"], aero["CM"])

--- 6.2 Wing + airplane geometry ---

    wing = asb.Wing(
        name="Main wing",
        symmetric=True,
        xsecs=[
            asb.WingXSec(xyz_le=[0, 0, 0],    chord=0.30, airfoil=asb.Airfoil("naca2412")),
            asb.WingXSec(xyz_le=[0.05, 1, 0], chord=0.18, airfoil=asb.Airfoil("naca2412")),
        ],
    )
    airplane = asb.Airplane(name="Test", wings=[wing])
    airplane.draw()                      # 3D view

--- 6.3 Aerodynamic analysis ---

    op = asb.OperatingPoint(velocity=20, alpha=4)   # m/s, deg
    aero = asb.AeroBuildup(airplane=airplane, op_point=op).run()
    print(aero["CL"], aero["CD"], aero["L"], aero["D"])

    Other solvers: asb.VortexLatticeMethod, asb.LiftingLine

--- 6.4 Design optimization (the core idea) ---

    opti = asb.Opti()                              # optimization problem
    span  = opti.variable(init_guess=2,  lower_bound=0.5)   # design variable
    chord = opti.variable(init_guess=0.3, lower_bound=0.05)
    # ... build geometry and aero using span, chord ...
    # opti.subject_to(L >= W)                      # "what must hold"
    # opti.minimize(D)                             # "what should be best"
    sol = opti.solve()
    print(sol(span), sol(chord))

Workflow: define variables -> build model with asb/np functions
          -> add constraints -> set objective -> solve -> sol(var)

Rule: inside an Opti model use np = aerosandbox.numpy, not plain numpy,
and avoid if/else on variables (use np.where / np.softmax instead).


================================================================
 7. REFERENCES
================================================================

Repo, docs and tutorials:  https://github.com/peterdsharpe/AeroSandbox
Tutorials folder in the repo: /tutorial  (start with 01 - Optimization)