pop-automation-pipeline-demo/
├── .gitignore                 # Ignores local DB credentials, temp files, and virtual environments
├── README.md                  # Architecture overview, setup steps, and screenshots of your demo run
├── requirements.txt           # pandas, faker, openpyxl, pyodbc, sqlalchemy
├── sql/
│   ├── 01_schema_setup.sql    # Creates POP_Staging, POP_Exceptions, and Group_Status_Tracker
│   └── 02_sp_Run_POP_Audit.sql# Your core audit gatekeeper stored procedure
├── notebooks/
│   ├── 01_generate_synthetic_census.ipynb  # Creates fake raw Excel with planted errors
│   └── 02_run_pop_pipeline_demo.ipynb      # Runs Stages 1–5 end-to-end
└── simulated_folders/         # Include .gitkeep files so empty folders show up on GitHub
    ├── 01_portal_intake/
    ├── 02_archive/
    └── 03_wlt_sftp_outbox/
