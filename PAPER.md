# Why AI Explanations Feel Clear but Don't Stick: The Design Rationale for an Evidence-Based AI Tutoring Skill

## 1. The problem

Large language models are excellent explainers. Ask about a concept and they return a complete, well-structured answer. That is the problem. Learning research consistently finds that the feeling of understanding is a poor guide to actual learning. In a controlled study of university physics, students in active-learning sessions learned more than students taught by polished lectures, yet rated their own learning lower (Deslauriers et al., 2019). A fluent AI answer works like a polished lecture available on demand.

Unstructured AI use can also directly harm learning. In a field experiment with nearly 1,000 secondary-school mathematics students, those given unrestricted GPT-4 did better during practice. Once access was removed, they scored 17% lower than a control group. A version with pedagogical guardrails largely avoided this harm (Bastani et al., 2025). In contrast, an AI tutor built on teaching best practice, with brief explanations and attempts before answers, produced larger learning gains in less time than in-class active learning (Kestin et al., 2025). The technology itself is not the problem. The default way of interacting with it is.

Three mechanisms explain the gap. First, reading a complete explanation is passive. Retrieval, meaning producing information from memory, is what consolidates it (Karpicke & Roediger, 2008), and it outperforms even elaborative study such as concept mapping (Karpicke & Blunt, 2011). Second, one long answer ignores what the learner already knows, although the most effective instructional format changes as expertise grows (Kalyuga et al., 2003). Third, help that supplies only the answer gives no diagnosis of where reasoning failed. Tutoring that responds to individual solution steps comes close to the effectiveness of human tutors, while answer-only feedback has a much smaller effect (VanLehn, 2011).

## 2. What the skill does

*learning-coach* turns these findings into twelve rules for an AI tutor:

- Teach one concept at a time. End each turn with a question that requires using it, rather than "does that make sense?" (Karpicke & Roediger, 2008; Szpunar et al., 2013).
- Assess prior knowledge first, and let the learner attempt a problem or make a prediction before instruction (Kalyuga et al., 2003; Kornell et al., 2009; Sinha & Kapur, 2021).
- Ask learners to explain each step in their own words (Chi et al., 1994).
- Replace full solutions with a ladder of hints, and give feedback on each step of submitted working (Bastani et al., 2025; VanLehn, 2011).
- In revision, combine closed-book recall, mixed problem types, and spaced, repeated relearning of weak items (Cepeda et al., 2008; Dunlosky et al., 2013; Rawson et al., 2013; Rohrer et al., 2015).

The aim is not to make studying feel easier. It will often feel harder, because effortful retrieval and early failure are part of what makes learning last. Instead, the skill aligns the AI's teaching with how memory and understanding work, so that what feels learned in the conversation is still there in the exam.

## 3. Limitations

Most of the cited evidence comes from STEM courses and controlled studies. Effects vary across learners and topics, and some techniques, such as productive failure, require prior knowledge. The skill itself has not been evaluated experimentally.

## References

Bastani, H., Bastani, O., Sungu, A., Ge, H., Kabakcı, Ö., & Mariman, R. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. *Proceedings of the National Academy of Sciences, 122*(26), e2422633122. https://doi.org/10.1073/pnas.2422633122

Cepeda, N. J., Vul, E., Rohrer, D., Wixted, J. T., & Pashler, H. (2008). Spacing effects in learning: A temporal ridgeline of optimal retention. *Psychological Science, 19*(11), 1095–1102. https://doi.org/10.1111/j.1467-9280.2008.02209.x

Chi, M. T. H., de Leeuw, N., Chiu, M.-H., & LaVancher, C. (1994). Eliciting self-explanations improves understanding. *Cognitive Science, 18*(3), 439–477.

Deslauriers, L., McCarty, L. S., Miller, K., Callaghan, K., & Kestin, G. (2019). Measuring actual learning versus feeling of learning in response to being actively engaged in the classroom. *Proceedings of the National Academy of Sciences, 116*(39), 19251–19257. https://doi.org/10.1073/pnas.1821936116

Dunlosky, J., Rawson, K. A., Marsh, E. J., Nathan, M. J., & Willingham, D. T. (2013). Improving students' learning with effective learning techniques. *Psychological Science in the Public Interest, 14*(1), 4–58.

Kalyuga, S., Ayres, P., Chandler, P., & Sweller, J. (2003). The expertise reversal effect. *Educational Psychologist, 38*(1), 23–31.

Karpicke, J. D., & Blunt, J. R. (2011). Retrieval practice produces more learning than elaborative studying with concept mapping. *Science, 331*(6018), 772–775. https://doi.org/10.1126/science.1199327

Karpicke, J. D., & Roediger, H. L. (2008). The critical importance of retrieval for learning. *Science, 319*(5865), 966–968. https://doi.org/10.1126/science.1152408

Kestin, G., Miller, K., Klales, A., Milbourne, T., & Ponti, G. (2025). AI tutoring outperforms in-class active learning: An RCT introducing a novel research-based design in an authentic educational setting. *Scientific Reports, 15*, 17458. https://doi.org/10.1038/s41598-025-97652-6

Kornell, N., Hays, M. J., & Bjork, R. A. (2009). Unsuccessful retrieval attempts enhance subsequent learning. *Journal of Experimental Psychology: Learning, Memory, and Cognition, 35*(4), 989–998.

Rawson, K. A., Dunlosky, J., & Sciartelli, S. M. (2013). The power of successive relearning: Improving performance on course exams and long-term retention. *Educational Psychology Review, 25*, 523–548.

Rohrer, D., Dedrick, R. F., & Stershic, S. (2015). Interleaved practice improves mathematics learning. *Journal of Educational Psychology, 107*(3), 900–908.

Sinha, T., & Kapur, M. (2021). When problem solving followed by instruction works: Evidence for productive failure. *Review of Educational Research, 91*(5), 761–798. https://doi.org/10.3102/00346543211019105

Szpunar, K. K., Khan, N. Y., & Schacter, D. L. (2013). Interpolated memory tests reduce mind wandering and improve learning of online lectures. *Proceedings of the National Academy of Sciences, 110*(16), 6313–6317. https://doi.org/10.1073/pnas.1221764110

VanLehn, K. (2011). The relative effectiveness of human tutoring, intelligent tutoring systems, and other tutoring systems. *Educational Psychologist, 46*(4), 197–221. https://doi.org/10.1080/00461520.2011.611369
