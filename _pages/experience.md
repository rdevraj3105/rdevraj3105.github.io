---
layout: page
title: experience
permalink: /experience/
description:
nav: true
nav_order: 2
_styles: ../assets/css/timeline.css
horizontal: false
---

<link rel="stylesheet" href="../assets/css/timeline.css">
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.1/css/all.min.css">
<style>
@media (min-width: 661px) {
  .timeline {
    width: min(800px, 100%);
  }

  .direction-l,
  .direction-r {
    width: calc(50% - 30px);
  }
}

.modal .modal-dialog {
  max-width: 700px;
}
</style>

<body>
<hr>
<ul class="timeline">

<li>
    <div class="direction-l" data-toggle="modal" data-target="#apple">
        <div class="flag-wrapper">
            <span class="flag">Apple</span>
            <span class="time-wrapper"><span class="time">Jun. 2026 - Dec. 2026</span></span>
        </div>
        <div class="desc">
            <b>Industrial Engineering Intern</b> <br>
            Industrial Engineering & Innovation Team <br>
        </div>
    </div>
</li>

<li>
    <div class="direction-r" data-toggle="modal" data-target="#isye">
        <div class="flag-wrapper">
            <span class="flag">GT School of ISYE</span>
            <span class="time-wrapper"><span class="time">Sep. 2025 - Dec. 2025</span></span>
        </div>
        <div class="desc">
            <b>Undergraduate ISYE Tutor</b> <br>
            ISYE 3133 - Engineering Optimization <br>
        </div>
    </div>
</li>

<li>
    <div class="direction-l" data-toggle="modal" data-target="#optum">
        <div class="flag-wrapper">
            <span class="flag">Optum</span>
            <span class="time-wrapper"><span class="time">Summer 2025</span></span>
        </div>
        <div class="desc">
            <b>Data Engineering Intern</b> <br>
            Insights & Analytics Team <br>
        </div>
    </div>
</li>

<li>
    <div class="direction-r" data-toggle="modal" data-target="#ssog">
        <div class="flag-wrapper">
            <span class="flag">GT Ho Research Group</span>
            <span class="time-wrapper"><span class="time">Aug. 2024-May 2026</span></span>
        </div>
        <div class="desc">
            <b>Undergraduate Researcher | Space Systems Optimization Group</b> <br>
            Mars rover vehicle routing optimization <br>
        </div>
    </div>
</li>

<li>
    <div class="direction-l" data-toggle="modal" data-target="#gtan">
        <div class="flag-wrapper">
            <span class="flag">GT Angel Network</span>
            <span class="time-wrapper"><span class="time">Aug. 2024-present</span></span>
        </div>
        <div class="desc">
            <b>Senior Associate</b> <br>
            Developing GT's startup ecosystem<br>
        </div>
    </div>
</li>

<li>
    <div class="direction-r" data-toggle="modal" data-target="#cmu">
        <div class="flag-wrapper">
            <span class="flag">Carnegie Mellon University</span>
            <span class="time-wrapper"><span class="time">Summer 2024</span></span>
        </div>
        <div class="desc">
            <b>Summer Undergraduate Research Fellow</b> <br>
            Data Science and ML for Healthcare Analytics <br>
        </div>
    </div>
</li>

<li>
    <div class="direction-l" data-toggle="modal" data-target="#act_lab">
        <div class="flag-wrapper">
            <span class="flag">GT ACT Lab</span>
            <span class="time-wrapper"><span class="time">Jan. 2024 - May 2024</span></span>
        </div>
        <div class="desc">
            <b>Undergraduate Research Assistant: Autonomous & Connected Transportation</b> <br>
            Optimization models for transportation<br>
        </div>
    </div>
</li>

</ul>

<!-- All modals -->
<div>
    <!-- Apple Modal -->
    <div class="modal fade" id="apple" tabindex="-1" role="dialog" aria-labelledby="appleLabel" aria-hidden="true">
        <div class="modal-dialog" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="appleLabel">Apple</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <div class="modal-body">
                    <p><i class='fas fa-id-badge'></i> &nbsp;Industrial Engineering PM Intern</p>
                    <p>
                        <ul>
                        <li>Built a Python/SimPy discrete-event simulation engine from scratch to replace proprietary AnyLogic software, achieving KPI accuracy within 0.1% and projecting $150K+ in annual licensing and headcount savings.</li>
                        <li>Designed a holistic data-driven framework to evaluate global manufacturing locations across 5 dimensions, influencing supply chain teams to incorporate new metrics into strategic decision-making.</li>
                        <li>Engineered a reusable multi-period supply chain disruption optimization modeling framework with Python/Gurobi to simulate demand variability, natural disasters, and logistics failures, enabling scalable scenario analysis across 6 cross-functional teams.</li>
                        <li>Developed a standardized work measurement framework for industrial manufacturing applications and conducted on-site assessments for validation.</li>
                        </ul>
                    </p>
                    <p><i class='fas fa-calendar'></i> &nbsp;Jun. 2026 - Dec. 2026</p>
                    <p><i class='fas fa-map-marker-alt'></i> <em>&nbsp;Cupertino, CA</em> </p>
                </div>
            </div>
        </div>
    </div>

<!-- GT ISYE Modal -->
<div class="modal fade" id="isye" tabindex="-1" role="dialog" aria-labelledby="isyeLabel" aria-hidden="true">
    <div class="modal-dialog" role="document">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title" id="isyeLabel">GT School of ISYE</h5>
                <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                </button>
            </div>
            <div class="modal-body">
                <p><i class='fas fa-id-badge'></i> &nbsp;Undergraduate ISYE Tutor</p>
        <ul>
            <li>Tutored 70+ students in optimization topics, including linear programming, MILP, solution methods, and network models.</li>
        </ul>
        <p><i class='fas fa-calendar'></i> &nbsp;September 2025 - December 2025</p>
        <p><i class='fas fa-map-marker-alt'></i> <em>&nbsp;Atlanta, GA</em></p>
        </div>
        </div>
    </div>
</div>

<div>
    <!-- Optum Modal -->
    <div class="modal fade" id="optum" tabindex="-1" role="dialog" aria-labelledby="optumLabel" aria-hidden="true">
        <div class="modal-dialog" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="optumLabel">Optum</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <div class="modal-body">
                    <p><i class='fas fa-id-badge'></i> &nbsp;Data Engineering Intern</p>
                    <p>
                        <ul>
                        <li>Developed a Spark-based Python library deployed in Azure Databricks to compute AHRQ Quality & Patient Safety measures from ICD-10 healthcare data, replacing legacy SAS systems and saving $36K annually.</li>
                        <li>Reduced processing time by 90% (10 hrs to less than 1 hr) by optimizing with Pandas UDFs and Databricks.</li>
                        </ul>
                    </p>
                    <p><i class='fas fa-calendar'></i> &nbsp;Jun. 2025 - Aug. 2025</p>
                    <p><i class='fas fa-map-marker-alt'></i> <em>&nbsp;Minneapolis, MN</em> </p>
                </div>
            </div>
        </div>
    </div>

    <!-- SSOG Modal -->
    <div class="modal fade" id="ssog" tabindex="-1" role="dialog" aria-labelledby="ssogLabel" aria-hidden="true">
        <div class="modal-dialog" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="ssogLabel">Georgia Tech Space Systems Optimization Group</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <div class="modal-body">
                    <p><i class='fas fa-id-badge'></i> &nbsp;Undergraduate Researcher</p>
                    <p>
                        <ul>
                        <li>First-author research on multi-scale path planning for planetary rovers & presenter at AIAA ASCEND 2026.</li>
                        <li>Developed a three-layer planetary rover routing framework integrating A* search, Mixed-Integer Linear Programming (Pyomo/Gurobi), and stochastic local replanning to optimize multi-site navigation under uncertain terrain conditions.</li>
                        <li>Reduced replanning from 52K+ variables and 62K+ constraints to a hierarchical model solved in under 7 seconds.</li>
                        <li>Designed an adaptive local planning framework using terrain interpolation and stochastic replanning for obstacle avoidance under partial observability.</li>
                        <li>Awarded Georgia Tech’s President’s Undergraduate Research Travel Award.</li>
                        </ul>
                    </p>
                    <p><i class='fas fa-calendar'></i> &nbsp;Aug. 2024 - May 2026</p>
                    <p><i class='fas fa-map-marker-alt'></i> <em>&nbsp;Atlanta, GA</em> </p>
                </div>
            </div>
        </div>
    </div>

    <!-- GTAN Modal -->
    <div class="modal fade" id="gtan" tabindex="-1" role="dialog" aria-labelledby="gtanLabel" aria-hidden="true">
        <div class="modal-dialog" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="gtanLabel">GT Angel Network</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <div class="modal-body">
                    <p><i class='fas fa-id-badge'></i> &nbsp;Senior Associate</p>
                    <p>
                        <ul>
                        <li>Lead Georgia Tech’s first angel investment network, sourcing 20+ startups from a 100+ deal pipeline and supporting over $6.5M in connected capital.</li>
                        </ul>
                    </p>
                    <p><i class='fas fa-calendar'></i> &nbsp;Aug. 2024–present</p>
                    <p><i class='fas fa-map-marker-alt'></i> <em>&nbsp;Atlanta, GA</em> </p>
                </div>
            </div>
        </div>
    </div>

    <!-- CMU Stats Modal -->
    <div class="modal fade" id="cmu" tabindex="-1" role="dialog" aria-labelledby="cmuStatsLabel" aria-hidden="true">
        <div class="modal-dialog" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="cmuStatsLabel">CMU Stats & Data Science</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <div class="modal-body">
                    <p><i class='fas fa-id-badge'></i> &nbsp;Summer Undergraduate Research Fellow</p>
                    <p>
                        <ul>
                        <li>Selected for a competitive national research program at Carnegie Mellon University focusing on data science and machine learning for healthcare challenges.</li>
                        <li>Developed regression (linear, lasso, ridge) and machine learning models to analyze the impact of health behaviors on child mortality and birthweight at the county level.</li>
                        <li>Evaluated and compared models using 10-fold cross-validation; selected linear regression for its 5% lower root mean squared error (RMSE), enhancing low birthweight prediction accuracy.</li>
                        </ul>
                    </p>
                    <p><i class='fas fa-calendar'></i> &nbsp;Summer 2024</p>
                    <p><i class='fas fa-map-marker-alt'></i> <em>&nbsp;Pittsburgh, PA</em> </p>
                </div>
            </div>
        </div>
    </div>

    <!-- ACT Lab Modal -->
    <div class="modal fade" id="act_lab" tabindex="-1" role="dialog" aria-labelledby="actLabLabel" aria-hidden="true">
        <div class="modal-dialog" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="actLabLabel">GT Autonomous & Connected Transportation Lab</h5>
                    <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                    <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <div class="modal-body">
                    <p><i class='fas fa-id-badge'></i> &nbsp;Undergraduate Research Assistant</p>
                    <p>
                        <ul>
                        <li>Developed a multi-objective optimization model in Python with Pyomo and Gurobi to improve transportation accessibility, safety, and equity across diverse zones.</li>
                        </ul>
                    </p>
                    <p><i class='fas fa-calendar'></i> &nbsp;Jan. 2024 - May 2024</p>
                    <p><i class='fas fa-map-marker-alt'></i> <em>&nbsp;Atlanta, GA</em> </p>
                </div>
            </div>
        </div>
    </div>

</div>

<br>
<br>
<hr>
<br>
<br>
<script src="https://code.jquery.com/jquery-3.5.1.slim.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.5.3/dist/umd/popper.min.js"></script>
<script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/js/bootstrap.min.js"></script>

<!-- Script to ensure dark mode compatibility with Bootstrap modals -->
<script>
document.addEventListener('DOMContentLoaded', function() {
    // Function to update modal styles based on current theme
    function updateModalStyles() {
        const isDarkMode = document.documentElement.getAttribute('data-theme') === 'dark';
        const modals = document.querySelectorAll('.modal-content');
        
        modals.forEach(modal => {
            // Let CSS variables handle the styling
            // This is just to trigger a refresh if needed
            modal.style.backgroundColor = '';
            modal.style.color = '';
        });
    }
    
    // Run once on page load
    updateModalStyles();
    
    // Set up a MutationObserver to watch for theme changes
    const observer = new MutationObserver(mutations => {
        mutations.forEach(mutation => {
            if (mutation.attributeName === 'data-theme') {
                updateModalStyles();
            }
        });
    });
    
    // Start observing the document element for attribute changes
    observer.observe(document.documentElement, { attributes: true });
});
</script>
