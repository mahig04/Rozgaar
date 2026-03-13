rozgaar/
│
├── frontend/                # Vite + React Application
│
├── backend/                 # Node.js + Express Server
│
├── ai/                      # Python AI Services
│
└── README.md


frontend/
│
├── public/
│
├── src/
│
│   ├── assets/              # Images, icons
│
│   ├── components/          # Reusable UI components
│   │   ├── Navbar.jsx
│   │   ├── Sidebar.jsx
│   │   ├── ProjectCard.jsx
│   │   ├── MilestoneCard.jsx
│   │   └── Loader.jsx
│
│   ├── pages/               # Application pages
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   ├── Dashboard.jsx
│   │   ├── CreateProject.jsx
│   │   ├── ProjectDetails.jsx
│   │   ├── SubmitWork.jsx
│   │   └── Profile.jsx
│
│   ├── services/            # API calls to backend
│   │   ├── authService.js
│   │   ├── projectService.js
│   │   ├── milestoneService.js
│   │   └── aiService.js
│
│   ├── context/             # Global state
│   │   └── AuthContext.jsx
│
│   ├── hooks/
│   │   └── useAuth.js
│
│   ├── utils/
│   │   ├── helpers.js
│   │   └── constants.js
│
│   ├── App.jsx
│   └── main.jsx
│
├── package.json
└── vite.config.js


backend/
│
├── config/
│   └── db.js
│
├── controllers/
│   ├── authController.js
│   ├── projectController.js
│   ├── milestoneController.js
│   ├── escrowController.js
│   └── pfiController.js
│
├── models/
│   ├── User.js
│   ├── Project.js
│   ├── Milestone.js
│   ├── Submission.js
│   └── PFIScore.js
│
├── routes/
│   ├── authRoutes.js
│   ├── projectRoutes.js
│   ├── milestoneRoutes.js
│   ├── escrowRoutes.js
│   └── aiRoutes.js
│
├── middleware/
│   ├── authMiddleware.js
│   └── errorMiddleware.js
│
├── services/
│   ├── escrowService.js
│   ├── milestoneService.js
│   ├── pfiService.js
│   └── aiService.js
│
├── utils/
│   └── logger.js
│
├── server.js
├── app.js
├── package.json
└── .env


ai/
│
├── api/
│   ├── requirement_analysis.py
│   ├── verify_submission.py
│   └── pfi_calculator.py
│
├── services/
│   ├── milestone_generator.py
│   ├── code_evaluator.py
│   ├── content_evaluator.py
│   └── design_evaluator.py
│
├── models/
│   ├── milestone_schema.py
│   └── evaluation_schema.py
│
├── utils/
│   ├── github_parser.py
│   └── plagiarism_checker.py
│
├── main.py                  # FastAPI server
├── requirements.txt
└── .env