### Machine learning for Rwandan farmers and the Kinyarwanda language

I'm Principie, a final-year Software Engineering student at African Leadership University in Kigali, specialising in machine learning. I grew up in Bugesera, where seasonal floods destroy crops, and much of what I build is for farmers and for people who read and write Kinyarwanda.

I co-founded Raise Them Foundation, a non-profit that helps young people from refugee camps and low-income homes reach education, and I lead its technology work. I also manage data for Cooperative KAJU, an agricultural cooperative in the Eastern Province.

**Now:** my capstone on flood early warning for smallholder farmers, based on fieldwork with about 50 riverside farmers in Bugesera.

[principie.tech](https://principie.tech) · [LinkedIn](https://www.linkedin.com/in/principie)

#### Selected work

**Kinyarwanda News Classifier** · [code](https://github.com/PrincipieCyupe/Kinyarwanda-News-Classification-Model) · [live app](https://kinnews.streamlit.app) (free hosting, so it may need one click to wake)<br>
Sorts Kinyarwanda news into 14 categories, built on the 21,268 articles of the KINNEWS corpus. I ran seven experiments, from TF-IDF with linear models to BiGRU and 1D CNN, and kept the test set untouched. That exposed a class shift between the published splits, which cost the deep models about 30 points. I deployed the TF-IDF model, which held up best. Balanced class weights raised macro F1 from 0.415 to 0.575.<br>
*scikit-learn, TensorFlow, Keras, Streamlit*

**Flood Guardian** · [code](https://github.com/PrincipieCyupe/principie_cyubahiro_rl_summative) · [video](https://youtu.be/cIg7Uhnmsw0)<br>
A reinforcement learning environment set in a riverside village in Rwanda's Eastern Province. In flood season the river pushes crocodiles and hippos towards homes and crops, and the agent learns to move them back to the water without harming them. I ran 40 experiments across DQN, REINFORCE, A2C and PPO; the best DQN agent wins 95 to 100 percent of seasons. The repo explains why the policy gradient agents fell short, and serves the agent through an HTTP API and a 3D viewer.<br>
*PyTorch, TorchRL, Gymnasium, Three.js*

**RTF Academy** · [backend](https://github.com/PrincipieCyupe/RTF_Academy_backend) · [site](https://rtf-academy-front-end-rose.vercel.app)<br>
Raise Them Foundation's e-learning platform: courses, learner progress, quizzes and certificates. I led the student team that built it in ALU's Enterprise Innovation Program.<br>
*Django REST Framework, PostgreSQL, Firebase, AWS S3, React*

**Umuhinzi Plus** · [code](https://github.com/PrincipieCyupe/Umuhinzi_plus-App)<br>
A Flutter app for Rwandan smallholder farmers with WFP market prices, district weather and farming tips, built with Clean Architecture and BLoC. Team project; I wrote 75 of its 142 commits.<br>
*Flutter, Firebase, BLoC*

**DriveGuard** · CMU-Africa Bridge Program, team project<br>
An in-vehicle system that detects driver fatigue from eye closure, yawning and head nodding, then escalates from a warning to the driver to an alert for traffic police with the car's location. It was our class's top project and one of four winners at the programme final.<br>
*Edge AI, computer vision, IoT*

Also here: a [mobile money analytics pipeline](https://github.com/PrincipieCyupe/MOMO-data_analysis) (Python, MySQL, Flask) and a [Kigali City Directory](https://github.com/PrincipieCyupe/Kigali-City-Directory-by-Principie) app (Flutter, Firestore).

#### Tools I use

**Machine learning**<br>
![Python](https://img.shields.io/badge/Python-1f2328?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-1f2328?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-1f2328?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-1f2328?style=flat-square&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1f2328?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-1f2328?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1f2328?style=flat-square&logo=numpy&logoColor=white)

**Apps and data**<br>
![Django](https://img.shields.io/badge/Django-1f2328?style=flat-square&logo=django&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-1f2328?style=flat-square&logo=flask&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1f2328?style=flat-square&logo=streamlit&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-1f2328?style=flat-square&logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-1f2328?style=flat-square&logo=firebase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1f2328?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-1f2328?style=flat-square&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-1f2328?style=flat-square&logo=javascript&logoColor=white)

**Workflow**<br>
![Git](https://img.shields.io/badge/Git-1f2328?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1f2328?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-1f2328?style=flat-square&logo=linux&logoColor=white)
