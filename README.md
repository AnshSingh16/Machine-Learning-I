<!-- README.md (HTML version) -->
<div>
  <h1>📘 Machine Learning Notes (Columbia University – Lecture Series)</h1>

  <p>
    These are my structured notes summarizing the <strong>Columbia University
    Machine Learning</strong> course by Prof. John Paisley. The repository
    organizes lecture PDFs into a clear and intuitive overview covering
    regression, classification, probabilistic models, maximum-margin methods,
    trees, kernels, and more.
  </p>

  <hr/>

  <h2>📚 Table of Contents</h2>
  <ol>
    <li><a href="#1-introduction-to-machine-learning">Introduction to Machine Learning</a></li>
    <li><a href="#2-linear-regression">Linear Regression</a></li>
    <li><a href="#3-least-squares-linear-regression">Least Squares Linear Regression</a></li>
    <li><a href="#4-regression-with--without-regularization">Regression With &amp; Without Regularization</a></li>
    <li><a href="#5-bayesian-linear-regression">Bayesian Linear Regression</a></li>
    <li><a href="#6-underdetermined-linear-regression">Underdetermined Linear Regression</a></li>
    <li><a href="#7-classification">Classification</a></li>
    <li><a href="#8-linear-classification">Linear Classification</a></li>
    <li><a href="#9-logistic-regression">Logistic Regression</a></li>
    <li><a href="#10-feature-expansions--kernels">Feature Expansions &amp; Kernels</a></li>
    <li><a href="#11-maximum-margin-classifiers-svms">Maximum Margin Classifiers (SVMs)</a></li>
    <li><a href="#12-decision-trees-bagging--random-forests">Decision Trees, Bagging &amp; Random Forests</a></li>
  </ol>

  <hr/>

  <h2 id="1-introduction-to-machine-learning">1. Introduction to Machine Learning</h2>
  <p>
    This lecture introduces:
  </p>
  <ul>
    <li>Supervised vs. unsupervised learning</li>
    <li>Regression vs. classification tasks</li>
    <li>Probabilistic models and maximum likelihood</li>
    <li>Gaussian distributions and i.i.d assumptions</li>
    <li>ML pipeline: <em>Model → Optimization → Evaluation</em></li>
  </ul>

  <h2 id="2-linear-regression">2. Linear Regression</h2>
  <p>Topics include:</p>
  <ul>
    <li>Relationship between variables</li>
    <li>Example: Old Faithful geyser data</li>
    <li>Fitting a straight-line model <code>y = w0 + w1 x</code></li>
    <li>Visual intuition of regression lines</li>
  </ul>

  <h2 id="3-least-squares-linear-regression">3. Least Squares Linear Regression</h2>
  <p>Key topics:</p>
  <ul>
    <li>Objective:
      <pre><code>min_w ||y - Xw||^2</code></pre>
    </li>
    <li>Closed-form solution:
      <pre><code>w_LS = (Xᵀ X)^(-1) Xᵀ y</code></pre>
    </li>
    <li>Probabilistic interpretation: Gaussian noise</li>
    <li>Bias and variance of the least squares estimator</li>
  </ul>

  <h2 id="4-regression-with--without-regularization">4. Regression With &amp; Without Regularization</h2>
  <p>Concepts:</p>
  <ul>
    <li>Ridge regression:
      <pre><code>min_w ||y - Xw||^2 + λ ||w||^2</code></pre>
    </li>
    <li>Shrinks parameters to reduce overfitting</li>
    <li>Bias–Variance tradeoff</li>
    <li>Improves stability when features are correlated</li>
  </ul>

  <h2 id="5-bayesian-linear-regression">5. Bayesian Linear Regression</h2>
  <p>Covers:</p>
  <ul>
    <li>Prior: <code>w ~ N(0, λ⁻¹ I)</code></li>
    <li>Likelihood: <code>y ~ N(Xw, σ² I)</code></li>
    <li>Posterior is Gaussian:
      <pre><code>p(w|X,y) = N(μ, Σ)</code></pre>
    </li>
    <li>MAP estimate links to ridge regression</li>
  </ul>

  <h2 id="6-underdetermined-linear-regression">6. Underdetermined Linear Regression</h2>
  <p>When <code>d &gt;&gt; n</code>, many solutions exist. Topics:</p>
  <ul>
    <li>Minimum-norm solution:
      <pre><code>w_LN = Xᵀ (X Xᵀ)^(-1) y</code></pre>
    </li>
    <li>Lagrange multiplier formulation</li>
    <li>Null space and geometry of underdetermined systems</li>
  </ul>

  <h2 id="7-classification">7. Classification</h2>
  <p>Introduces:</p>
  <ul>
    <li>Binary &amp; multiclass classification</li>
    <li>Bayes decision rule</li>
    <li>Gaussian class-conditionals and optimal boundaries</li>
    <li>Misclassification probability</li>
  </ul>

  <h2 id="8-linear-classification">8. Linear Classification</h2>
  <p>Topics:</p>
  <ul>
    <li>Linear decision rule:
      <pre><code>ŷ = sign(xᵀ w + w0)</code></pre>
    </li>
    <li>Connection to LDA (linear discriminant analysis)</li>
    <li>Geometry of separating hyperplanes</li>
    <li>Limits of linear classifiers</li>
  </ul>

  <h2 id="9-logistic-regression">9. Logistic Regression</h2>
  <p>Focuses on:</p>
  <ul>
    <li>Logistic model:
      <pre><code>p(y=1|x) = σ(wᵀ x)</code></pre>
    </li>
    <li>Cross-entropy loss and gradient descent</li>
    <li>Probabilistic interpretation of predictions</li>
    <li>Nonlinear boundaries via feature expansions</li>
  </ul>

  <h2 id="10-feature-expansions--kernels">10. Feature Expansions &amp; Kernels</h2>
  <p>Covers:</p>
  <ul>
    <li>Polynomial and other feature expansions</li>
    <li>Why linear models fail on nonlinear patterns</li>
    <li>Kernel trick:
      <pre><code>K(x, x') = φ(x)ᵀ φ(x')</code></pre>
    </li>
    <li>Common kernels: polynomial, RBF (Gaussian), sigmoid</li>
    <li>Relation to SVMs and kernelized classifiers</li>
  </ul>

  <h2 id="11-maximum-margin-classifiers-svms">11. Maximum Margin Classifiers (SVMs)</h2>
  <p>Concepts include:</p>

  <h3>Hard-Margin SVM</h3>
  <pre><code>min_{w,w0} 1/2 ||w||^2
subject to y_i (wᵀ x_i + w0) ≥ 1</code></pre>

  <p>
    The margin is the shortest distance from the hyperplane to the closest
    points. Only <em>support vectors</em> influence the final separator.
  </p>

  <h3>Soft-Margin SVM</h3>
  <pre><code>min 1/2 ||w||^2 + λ ∑ ξ_i
subject to y_i (wᵀ x_i + w0) ≥ 1 - ξ_i, ξ_i ≥ 0</code></pre>

  <h3>Kernel SVM</h3>
  <p>
    Replace dot products with kernels:
    <pre><code>K(x_i, x_j) = φ(x_i)ᵀ φ(x_j)</code></pre>
    This enables nonlinear decision boundaries via an implicit feature map.
  </p>

  <h2 id="12-decision-trees-bagging--random-forests">12. Decision Trees, Bagging &amp; Random Forests</h2>

  <h3>Decision Trees</h3>
  <ul>
    <li>Recursive binary splits with tests like <code>x_j &gt; t</code></li>
    <li>Regression trees: minimize squared error in each region</li>
    <li>Classification trees: use Gini, Entropy, or misclassification error</li>
    <li>Top-down greedy growth; leaves give mean/majority predictions</li>
  </ul>

  <h3>Overfitting &amp; Pruning</h3>
  <p>Trees easily overfit. Common practice: grow a large tree and prune back.</p>

  <h3>Bagging (Bootstrap Aggregation)</h3>
  <ul>
    <li>Resample the data (with replacement) B times</li>
    <li>Train model (e.g., tree) on each bootstrap sample</li>
    <li>Average predictions (regression) or majority vote (classification)</li>
    <li>Reduces variance of high-variance learners like trees</li>
  </ul>

  <h3>Random Forests</h3>
  <ul>
    <li>Bagged trees with additional randomness: at each split, consider only a random subset of features</li>
    <li>Reduces correlation between trees → better ensemble performance</li>
    <li>Often requires minimal tuning (forest size, m features per split)</li>
  </ul>

  <hr/>

