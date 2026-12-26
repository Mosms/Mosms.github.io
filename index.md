---
layout: homepage
---

## About Me

I'm a Ph.D. candidate in the [BASICS Lab](https://basics.sjtu.edu.cn/) at [Shanghai Jiao Tong University](https://www.sjtu.edu.cn/), where I'm advised by Prof. [Yuxi Fu](https://basics.sjtu.edu.cn/~yuxi/).

My personal blog, [Mologs](https://mosms.github.io/Mologs/), features interesting things I come across and find worth sharing.

[中文主页](./zhindex.html)

## Research Interests

My current research focuses on reachability and related verification problems in [**V**ector **A**ddition **S**ystems (with **S**tates)](https://en.wikipedia.org/wiki/Vector_addition_system), within the broader area of <a class="research-topic" href="https://en.wikipedia.org/wiki/Theoretical_computer_science">theoretical computer science</a>. 
What particularly interests me is what I see as one of the central ideas in this area: developing **finite** symbolic representations, effective algorithms, and structural proof techniques for reasoning about **infinite**-state systems.

Beyond this core research, I am broadly interested in <a class="research-topic" href="https://en.wikipedia.org/wiki/Theoretical_physics">theoretical physics</a>, <a class="research-topic" href="https://en.wikipedia.org/wiki/Mechanistic_interpretability">mechanistic interpretability</a>, and <a class="research-topic" href="https://en.wikipedia.org/wiki/AI_safety">AI safety</a>. 
At the core of these interests is the aim of capturing complex, high-dimensional behavior through simpler and more human-understandable structures.


## Publications

<article class="publication">
  <h3 class="publication-title"><a href="https://arxiv.org/abs/2607.14983" target="_blank" rel="noopener">3-VASS Reachability is in EXPSPACE</a></h3>
  <p class="publication-authors"><a href="https://chenweijun.cc/" target="_blank" rel="noopener">Weijun Chen</a>, <strong>Bo Fu</strong>, <a href="https://basics.sjtu.edu.cn/~yuxi/" target="_blank" rel="noopener">Yuxi Fu</a>, <a href="https://basics.sjtu.edu.cn/~longhuan/" target="_blank" rel="noopener">Huan Long</a>, Chengfeng Xue, <a href="https://basics.sjtu.edu.cn/~yangqizhe/" target="_blank" rel="noopener">Qizhe Yang</a>, and <a href="https://www.zhengyangluo.com/" target="_blank" rel="noopener">Yangluo Zheng</a>.</p>
  <details class="publication-abstract">
    <summary><span class="publication-meta"><em><a class="publication-venue" href="https://etaps.org/2027/conferences/fossacs/" title="29th International Conference on Foundations of Software Science and Computation Structures" target="_blank" rel="noopener">FoSSaCS 2027</a> (to appear).</em> <a href="https://arxiv.org/abs/2607.14983" target="_blank" rel="noopener">arXiv</a> · <a href="https://arxiv.org/pdf/2607.14983" target="_blank" rel="noopener">PDF</a></span><span class="publication-abstract__label">Abstract</span></summary>
    <div class="publication-abstract__body">
      <p><strong>Abstract.</strong> A VASS can be viewed as a finite-state automaton manipulating a fixed number (called its dimension) of counters holding non-negative values. The reachability problem, asking whether there is a run from one configuration, defined by a state and values of the counters, to another configuration, has been a long-standing algorithmic challenge in theoretical computer science. When the dimension is part of the input, the problem has been shown to be ACKERMANN-complete in 2021.</p>
      <p>For fixed dimension greater than 2, and in particular for dimension 3, the exact complexity of the reachability problem remains unclear. For a long time the known algorithms for the 3-dimensional VASS reachability problem had been non-elementary, while the best known lower bound is merely PSPACE hardness inherited from dimension 2. A recent breakthrough in (Czerwiński, Jecker, Lasota, Orlikowski, ICALP 2025) gave the first elementary upper bound for the problem, namely 2-EXPSPACE.</p>
      <p>In this paper it is shown that the reachability problem in 3-VASS belongs to EXPSPACE. The proof is based on a hierarchical pumpability analysis, yielding a doubly-exponential length bound on the shortest runs between two configurations.</p>
    </div>
  </details>
</article>

<article class="publication">
  <h3 class="publication-title"><a href="https://arxiv.org/abs/2612.41091" target="_blank" rel="noopener">Reachability with One Bounded Counter is PSPACE-Complete with One State</a></h3>
  <p class="publication-authors"><a href="https://chenweijun.cc/" target="_blank" rel="noopener">Weijun Chen</a>, <strong>Bo Fu</strong>, <a href="https://basics.sjtu.edu.cn/~yuxi/" target="_blank" rel="noopener">Yuxi Fu</a>, <a href="http://henry.sinclair-banks.com/" target="_blank" rel="noopener">Henry Sinclair-Banks</a>, Chengfeng Xue, and <a href="https://www.zhengyangluo.com/" target="_blank" rel="noopener">Yangluo Zheng</a>.</p>
  <details class="publication-abstract">
    <summary><span class="publication-meta"><em>Preprint, 2026.</em> <a href="https://arxiv.org/abs/2612.41091" target="_blank" rel="noopener">arXiv</a> · <a href="https://arxiv.org/pdf/2612.41091" target="_blank" rel="noopener">PDF</a></span><span class="publication-abstract__label">Abstract</span></summary>
    <div class="publication-abstract__body">
      <p><strong>Abstract.</strong> In this paper, we prove that the following problem is PSPACE-complete when all inputs are encoded in binary. For a given natural number <i>B</i>, an initial value <i>x</i> ∈ [0, <i>B</i>], a target <i>y</i> ∈ [0, <i>B</i>], and transitions <i>t</i><sub>1</sub>, …, <i>t</i><sub><i>n</i></sub> ∈ [−<i>B</i>, <i>B</i>], is it possible to reach <i>y</i> from <i>x</i> by repeatedly adding transitions whilst never leaving the interval [0, <i>B</i>]? This lower bound improves Fearnley and Jurdziński's PSPACE lower bound for reachability in bounded one-counter automata (2013) and resolves an open problem of Haase, Ouaknine, and Worrell (2015).</p>
      <p>This bounded one-counter reachability problem is an important sub-problem of reachability in Vector Addition Systems without states (VAS). A <i>d</i>-dimensional VAS (<i>d</i>-VAS) consists of <i>d</i> non-negative integer counters that can be additively updated by integer-vector transitions (and that are not explicitly bounded). It has long been known that reachability in 1-VAS is NP-complete. Recently, the community's understanding of <i>d</i>-VAS reachability has massively improved. In 2026, the problem has been proved to be PSPACE-hard for <i>d</i> ≥ 3 by Kamiński and Lasota, and in PSPACE for <i>d</i> ≤ 5 by Chen, B. Fu, and Y. Fu. A corollary of our main result is the fact that reachability in 2-VAS is also PSPACE-complete. This closes a line of research into low-dimensional VAS reachability.</p>
    </div>
  </details>
</article>

<article class="publication">
  <h3 class="publication-title"><a href="https://arxiv.org/abs/2612.16994" target="_blank" rel="noopener">Reachability in 3-VASS Is PSPACE-Complete</a></h3>
  <p class="publication-authors"><a href="https://chenweijun.cc/" target="_blank" rel="noopener">Weijun Chen</a>, <strong>Bo Fu</strong>, <a href="https://basics.sjtu.edu.cn/~yuxi/" target="_blank" rel="noopener">Yuxi Fu</a>, <a href="https://basics.sjtu.edu.cn/~longhuan/" target="_blank" rel="noopener">Huan Long</a>, Chengfeng Xue, <a href="https://basics.sjtu.edu.cn/~yangqizhe/" target="_blank" rel="noopener">Qizhe Yang</a>, and <a href="https://www.zhengyangluo.com/" target="_blank" rel="noopener">Yangluo Zheng</a>.</p>
  <details class="publication-abstract">
    <summary><span class="publication-meta"><em>Preprint, 2026.</em> <a href="https://arxiv.org/abs/2612.16994" target="_blank" rel="noopener">arXiv</a> · <a href="https://arxiv.org/pdf/2612.16994" target="_blank" rel="noopener">PDF</a></span><span class="publication-abstract__label">Abstract</span></summary>
    <div class="publication-abstract__body">
      <p><strong>Abstract.</strong> The reachability problem for vector addition systems with states (VASS) asks whether a finite-state machine with nonnegative counters can reach from source configuration to target configuration. For the case with three counters (3-VASS), it is known to be PSPACE-hard and to belong to EXPSPACE under binary encoding. We settle it as PSPACE-complete, which is the first completeness result for fixed-dimensional VASS with non-semilinear reachable sets.</p>
      <p>To prove the PSPACE membership, we establish an exponential upper bound on the shortest reachability witness in 3-VASS. Instead of proving this bound directly, we extend the existing research framework for VASS reachability by generalizing the endpoints from vectors to linear sets. We prove that every pair in this extended framework on 3-VASS admits the linear endpoint property (LEP): if the pair is reachable, then there is an exponential-length witness for some pair of vectors in the endpoint sets, whose norm is linearly bounded by the base norm of the linear sets. We then define a hierarchy of subclasses of extended 3-VASS instances, namely pumping classes, and use special reductions to transfer LEP along this hierarchy, called LEP-reflecting reductions, from the most well-structured pumping class to the general class.</p>
    </div>
  </details>
</article>

<article class="publication">
  <h3 class="publication-title"><a href="https://arxiv.org/abs/2610.40012" target="_blank" rel="noopener">Reachability in Five-Dimensional Vector Addition Systems Is PSPACE-Complete</a></h3>
  <p class="publication-authors"><a href="https://chenweijun.cc/" target="_blank" rel="noopener">Weijun Chen</a>, <strong>Bo Fu</strong>, and <a href="https://basics.sjtu.edu.cn/~yuxi/" target="_blank" rel="noopener">Yuxi Fu</a>.</p>
  <details class="publication-abstract">
    <summary><span class="publication-meta"><em>Preprint, 2026.</em> <a href="https://arxiv.org/abs/2610.40012" target="_blank" rel="noopener">arXiv</a> · <a href="https://arxiv.org/pdf/2610.40012" target="_blank" rel="noopener">PDF</a></span><span class="publication-abstract__label">Abstract</span></summary>
    <div class="publication-abstract__body">
      <p><strong>Abstract.</strong> Vector addition systems (VAS) are a fundamental model of concurrent computation in which transitions update nonnegative integer counters by adding integer vectors, provided all counters remain nonnegative. Closely related to Petri nets, VAS are the single-state counterpart of vector addition systems with states (VASS), which use finitely many states to restrict the available transitions.</p>
      <p>A classical simulation of <em>d</em>-VASS by (<em>d</em>+3)-VAS connects their reachability problems, but the complexity-theoretic picture of fixed-dimensional VAS remains largely unclear. While reachability in 2-VASS is PSPACE-complete under binary encoding, the best known upper bound for 5-VAS was only elementary. We prove that every reachable 5-VAS instance has a reachability witness of length polynomial in its unary size.</p>
      <p>Consequently, 5-VAS reachability is NL-complete under unary encoding and PSPACE-complete under binary encoding. We also establish a polynomial factorization of the reachability relation of every <em>d</em>-VAS with <em>d</em> ≥ 3. For 5-VAS, this strengthens Hopcroft and Pansiot's effective semilinearity of reachability sets to the full reachability relation. For every fixed <em>d</em> ≥ 3, it also yields an F<sub><em>d</em></sub> upper bound for reachability in (<em>d</em>+3)-VAS.</p>
    </div>
  </details>
</article>


## Education

- Ph.D. candidate in Computer Science and Technology, **[Shanghai Jiao Tong University](https://en.sjtu.edu.cn/)**.
- B.Sc. in Computer Science and Technology, **[Kuang Yaming Honors School](https://dii.nju.edu.cn/kym_en/)**, **[Nanjing University](https://www.nju.edu.cn/en/)**.
    - Recipient of the National Scholarship.
    {% comment %}Certificate image kept at assets/images/national_BZK2024006849.jpg for private reference or future use.{% endcomment %}

<!-- ## Selected Projects

To be updated. -->
