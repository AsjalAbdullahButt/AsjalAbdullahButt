<a href="#projects"><img src="assets/banner.svg" width="100%" alt="Asjal Abdullah Butt, AI/ML Engineer. The question 'What has Asjal built?' is answered with two cited projects."></a>

### AI/ML Engineer working on LLMs, RAG, computer vision and Flutter apps

BS Computer Science, FAST-NUCES Lahore, 2026.

I build AI features and the software around them: the model or LLM pipeline, the FastAPI backend, and the web or Flutter app people use. I test models on data they haven't seen, and I publish the results, including where they fall short.

<a href="https://mail.google.com/mail/?view=cm&fs=1&to=asjal.abdullah.butt@gmail.com&su=Hi%20Asjal"><img src="assets/btn-email.svg" height="44" alt="Email me"></a>&nbsp;
<a href="https://www.linkedin.com/in/asjal-abdullah"><img src="assets/btn-linkedin.svg" height="44" alt="LinkedIn"></a>

## Projects

### [Defect Detection](https://github.com/AsjalAbdullahButt/Defect_Detection_System)

<a href="https://github.com/AsjalAbdullahButt/Defect_Detection_System"><img src="assets/defect-detection.svg" width="100%" alt="Metal castings pass under a scanner and come out marked normal, defective or needs review"></a>

Finds faulty metal castings from a photo and sends uncertain cases to a person. **0.90 F1 on 1,300 external images**, running on an ordinary CPU.

- **Hard problem:** the dataset's own test split leaked. 64 test images were exact copies of training images, and many more showed the same part rotated or flipped. I matched images by content, removed 588 copies, and added a check that fails if any overlap comes back.
- **What broke:** on photos from a second source, F1 fell from 0.998 to 0.90. The model had learned to use brightness, so it missed bright defective parts. Uncertain scores now go to a person, which catches some of these misses but not all.

`PyTorch` `ONNX` `FastAPI` `Streamlit` `Docker`

### [PaperTrail](https://github.com/AsjalAbdullahButt/PaperTrail)

<a href="https://github.com/AsjalAbdullahButt/PaperTrail"><img src="assets/papertrail.svg" width="100%" alt="A question is answered with two cited papers, and a third claim is struck out as unsupported"></a>

Answers questions from your documents, cites its sources and flags claims they don't support. Tested with **46 questions over 14 research papers**.

- **Hard problem:** search found the right paper 93% of the time, but the right passage only 49% of the time. Adding a second model to re-rank the results raised that to 64%.

`RAG` `FastAPI` `Next.js` `MySQL` `Redis` `Docker` · [Built July to November 2026](https://github.com/AsjalAbdullahButt/PaperTrail/commits)

### [Thrive AI](https://github.com/AsjalAbdullahButt/Thrive-AI)

<a href="https://github.com/AsjalAbdullahButt/Thrive-AI"><img src="assets/thrive-ai.svg" width="100%" alt="Wearable signals feed a phone app that shows a stress estimate and a supportive chat"></a>

Wellness app that estimates stress from wearable data. Final-year project, team of three: I built the **Flutter app, FastAPI backend and AI chat**.

- **What broke:** the limit on admin key guesses never triggered, and 25 wrong keys in a row got through. The key check ran before the limiter. I moved the limit in front of it and added a test that the 21st guess is blocked.

`Flutter` `FastAPI` `Groq` `scikit-learn` `MySQL` · [Built May to December 2026](https://github.com/AsjalAbdullahButt/Thrive-AI/commits)

### [Rehearse](https://github.com/AsjalAbdullahButt/Rehearse)

<a href="https://github.com/AsjalAbdullahButt/Rehearse"><img src="assets/rehearse.svg" width="100%" alt="A spoken answer is transcribed, two filler words are marked and counted, then pace and pauses are measured"></a>

Mock interview coach that asks questions aloud, transcribes your answers and scores them. Pace, pauses and filler words are **calculated in code**, not guessed by an LLM.

- **Hard problem:** two open tabs renewing the same login looked like a stolen session, so users were signed out everywhere. I added a database lock and a short grace period, and real reuse still ends the session.
- **What broke:** normal recordings were rejected. Browsers label them `audio/webm;codecs=opus`, but the server only accepted exactly `audio/webm`. It now ignores the codec part and still checks the file itself.

`Next.js` `TypeScript` `FastAPI` `Whisper` `Groq` `MySQL` · [Built September to October 2026](https://github.com/AsjalAbdullahButt/Rehearse/commits)

### [E-Commerce Platform](https://github.com/AsjalAbdullahButt/E-Commerce-Website)

<a href="https://github.com/AsjalAbdullahButt/E-Commerce-Website"><img src="assets/e-commerce.svg" width="100%" alt="A customer orders, stock drops from 12 to 11, the item is packed, and a rider delivers it"></a>

Online store with separate customer, admin and rider apps. **Stock is reserved at checkout** and repeated orders aren't duplicated.

- **What broke:** products added by an admin couldn't be bought. The admin page saved stock per size and colour, while checkout read an old single stock field. I fixed the mismatch and added a test that covers creating a product through to buying it.

`FastAPI` `MySQL` `JavaScript` `Docker` `GitHub Actions` · [Built May to July 2026](https://github.com/AsjalAbdullahButt/E-Commerce-Website/commits)

## Skills

**AI and machine learning**<br>
<a href="#skills"><img src="assets/skills/python.svg" height="38" alt="Python"></a>
<a href="#skills"><img src="assets/skills/pytorch.svg" height="38" alt="PyTorch"></a>
<a href="#skills"><img src="assets/skills/tensorflow.svg" height="38" alt="TensorFlow"></a>
<a href="#skills"><img src="assets/skills/scikitlearn.svg" height="38" alt="scikit-learn"></a>
<a href="#skills"><img src="assets/skills/opencv.svg" height="38" alt="OpenCV"></a>
<a href="#skills"><img src="assets/skills/huggingface.svg" height="38" alt="Hugging Face"></a>

**LLMs and RAG**<br>
<a href="#skills"><img src="assets/skills/langchain.svg" height="38" alt="LangChain"></a>
<a href="#skills"><img src="assets/skills/faiss.svg" height="38" alt="FAISS"></a>
<a href="#skills"><img src="assets/skills/openai.svg" height="38" alt="OpenAI API"></a>
<a href="#skills"><img src="assets/skills/googlegemini.svg" height="38" alt="Gemini API"></a>
<a href="#skills"><img src="assets/skills/groq.svg" height="38" alt="Groq API"></a>

**Backend and apps**<br>
<a href="#skills"><img src="assets/skills/fastapi.svg" height="38" alt="FastAPI"></a>
<a href="#skills"><img src="assets/skills/flutter.svg" height="38" alt="Flutter"></a>
<a href="#skills"><img src="assets/skills/react.svg" height="38" alt="React"></a>
<a href="#skills"><img src="assets/skills/nextdotjs.svg" height="38" alt="Next.js"></a>
<a href="#skills"><img src="assets/skills/typescript.svg" height="38" alt="TypeScript"></a>

**Data and tools**<br>
<a href="#skills"><img src="assets/skills/mysql.svg" height="38" alt="MySQL"></a>
<a href="#skills"><img src="assets/skills/sqlserver.svg" height="38" alt="SQL Server"></a>
<a href="#skills"><img src="assets/skills/postgresql.svg" height="38" alt="PostgreSQL"></a>
<a href="#skills"><img src="assets/skills/mongodb.svg" height="38" alt="MongoDB"></a>
<a href="#skills"><img src="assets/skills/redis.svg" height="38" alt="Redis"></a>
<a href="#skills"><img src="assets/skills/docker.svg" height="38" alt="Docker"></a>
<a href="#skills"><img src="assets/skills/git.svg" height="38" alt="Git"></a>
<a href="#skills"><img src="assets/skills/linux.svg" height="38" alt="Linux"></a>

## Contact

Questions about my work? Email me at [asjal.abdullah.butt@gmail.com](https://mail.google.com/mail/?view=cm&fs=1&to=asjal.abdullah.butt@gmail.com&su=Hi%20Asjal) or message me on [LinkedIn](https://www.linkedin.com/in/asjal-abdullah).
