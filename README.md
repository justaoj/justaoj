<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="art/crest-dark.svg">
    <img src="art/crest-light.svg" width="408" alt="Jaewon Choi, CLS/CSE, Seoul National University">
  </picture>
</p>
<p align="center">
  <a href="mailto:just_aoj@snu.ac.kr"><picture><source media="(prefers-color-scheme: dark)" srcset="art/email-dark.svg"><img src="art/email-light.svg" width="53" height="20" alt="Email"></picture></a><picture><source media="(prefers-color-scheme: dark)" srcset="art/seed-dark.svg"><img src="art/seed-light.svg" width="17" height="20" alt=""></picture><a href="https://github.com/justaoj/justaoj/blob/main/cv.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset="art/cv-dark.svg"><img src="art/cv-light.svg" width="39" height="20" alt="CV"></picture></a><picture><source media="(prefers-color-scheme: dark)" srcset="art/seed-dark.svg"><img src="art/seed-light.svg" width="17" height="20" alt=""></picture><a href="https://www.linkedin.com/in/justaoj/"><picture><source media="(prefers-color-scheme: dark)" srcset="art/linkedin-dark.svg"><img src="art/linkedin-light.svg" width="71" height="20" alt="LinkedIn"></picture></a><picture><source media="(prefers-color-scheme: dark)" srcset="art/seed-dark.svg"><img src="art/seed-light.svg" width="17" height="20" alt=""></picture><a href="https://minhaocui.github.io/mpl-lab/"><picture><source media="(prefers-color-scheme: dark)" srcset="art/mpl-dark.svg"><img src="art/mpl-light.svg" width="149" height="20" alt="Meta Perception Lab"></picture></a>
</p>

<h3 align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="art/h-about-dark.svg"><img src="art/h-about-light.svg" width="364" height="48" alt="About Me"></picture></h3>

<p align="center">
I'm a Computer Science and Engineering major at <b>Seoul National University</b> and an undergraduate researcher at the <b>Meta Perception Lab</b>, working on wireless sensing: contactless heart-rate and breathing detection from WiFi channel state information (CSI), and RF-based indoor perception. Before that, I worked on quantum-inspired algorithms for matching, search and sampling.
</p>

<p align="center">
<b>Learning</b>&nbsp; RF signal processing · Deep learning for sensing · Game AI<br>
<b>Beyond research</b>&nbsp; UI/UX design · IBM Qiskit Global Summer School 2026, Advanced Track<br>
<b>Languages</b>&nbsp; Korean · English · Mandarin
</p>

<h3 align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="art/h-projects-dark.svg"><img src="art/h-projects-light.svg" width="364" height="48" alt="Projects"></picture></h3>

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <br><a href="https://github.com/justaoj/gloRFINDel"><picture><source media="(prefers-color-scheme: dark)" srcset="art/p-glorfindel-dark.svg"><img src="art/p-glorfindel-light.svg" width="133" height="36" alt="gloRFINDel"></picture></a>
      <p><picture><source media="(prefers-color-scheme: dark)" srcset="art/b-python-dark.svg"><img src="art/b-python-light.svg" width="65" height="22" alt="Python"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-plutosdr-dark.svg"><img src="art/b-plutosdr-light.svg" width="78" height="22" alt="PlutoSDR"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-esp32-dark.svg"><img src="art/b-esp32-light.svg" width="56" height="22" alt="ESP32"></picture></p>
      <p>Passive RF localization: locating wireless transmitters indoors from their uplink signals, using low-cost software-defined radios.</p>
      <p>A joint operation of the Meta Perception Lab and SNU's Institute of New Media and Communications (INMC). Currently in progress. Code and details are restricted until declassified.<br>&nbsp;</p>
    </td>
    <td width="50%" valign="top" align="center">
      <br><a href="https://github.com/justaoj/airendil-mobile"><picture><source media="(prefers-color-scheme: dark)" srcset="art/p-airendil-dark.svg"><img src="art/p-airendil-light.svg" width="180" height="36" alt="AIRendil Mobile"></picture></a>
      <p><picture><source media="(prefers-color-scheme: dark)" srcset="art/b-esp32-dark.svg"><img src="art/b-esp32-light.svg" width="56" height="22" alt="ESP32"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-pytorch-dark.svg"><img src="art/b-pytorch-light.svg" width="73" height="22" alt="PyTorch"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-kotlin-dark.svg"><img src="art/b-kotlin-light.svg" width="59" height="22" alt="Kotlin"></picture></p>
      <p>Contact-free heart-rate sensing on an Android phone from two ESP32 WiFi boards. A small temporal convolutional network uses breathing phase to anticipate each beat.</p>
      <p>Pruned and int8-quantized with LiteRT, it runs in about 1.5 ms per update on a Galaxy S22. In a one-person test against an Apple Watch, it cut the mean error from 8.6 bpm (signal processing alone) to 2.9 bpm, about 3.5 bpm after pruning.<br>&nbsp;</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <br><a href="https://github.com/justaoj/cynthia_bot"><picture><source media="(prefers-color-scheme: dark)" srcset="art/p-cynthia-dark.svg"><img src="art/p-cynthia-light.svg" width="133" height="36" alt="cynthia_bot"></picture></a>
      <p><picture><source media="(prefers-color-scheme: dark)" srcset="art/b-python-dark.svg"><img src="art/b-python-light.svg" width="65" height="22" alt="Python"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-pytorch-dark.svg"><img src="art/b-pytorch-light.svg" width="73" height="22" alt="PyTorch"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-mcts-dark.svg"><img src="art/b-mcts-light.svg" width="60" height="22" alt="MCTS"></picture></p>
      <p>A bot that plays Pokémon Showdown's Gen 9 Random Battle by itself. It infers the opponent's hidden sets and searches for the best move. Went 73–27 in its first 100 rated games, climbing from a 1000 to a 2009 rating.</p>
      <p><b>In progress:</b> tuning the search to pull ahead of Foul Play, the leading open-source bot. The best candidate so far scored 215–185 over 400 games, a promising edge that is not yet statistically clear, and learned evaluators are being tested inside the search.<br>&nbsp;</p>
    </td>
    <td width="50%" valign="top" align="center">
      <br><a href="https://github.com/justaoj/outloud"><picture><source media="(prefers-color-scheme: dark)" srcset="art/p-outloud-dark.svg"><img src="art/p-outloud-light.svg" width="101" height="36" alt="OutLoud"></picture></a>
      <p><picture><source media="(prefers-color-scheme: dark)" srcset="art/b-react-native-dark.svg"><img src="art/b-react-native-light.svg" width="102" height="22" alt="React Native"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-typescript-dark.svg"><img src="art/b-typescript-light.svg" width="88" height="22" alt="TypeScript"></picture>&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-django-dark.svg"><img src="art/b-django-light.svg" width="67" height="22" alt="Django"></picture></p>
      <p>An Android app for rehearsing presentations: import your PDF slides, rehearse out loud, and get feedback and a score for every slide.</p>
      <p>Built by a four-person team; I led the UI/UX, a gesture-first design reworked after a heuristic evaluation. Bilingual, with 1,800+ automated tests and LLM-based grading on a Django backend. Released on <a href="https://m.onestore.co.kr/v2/ko-kr/app/0001013865"><picture><source media="(prefers-color-scheme: dark)" srcset="art/b-one-store-dark.svg"><img src="art/b-one-store-light.svg" width="87" height="22" alt="ONE Store" align="absmiddle"></picture></a><br>&nbsp;</p>
    </td>
  </tr>
</table>

<h3 align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="art/h-stack-dark.svg"><img src="art/h-stack-light.svg" width="364" height="48" alt="Tech Stack"></picture></h3>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="art/b-python-dark.svg"><img src="art/b-python-light.svg" width="65" height="22" alt="Python"></picture>&nbsp;&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-java-dark.svg"><img src="art/b-java-light.svg" width="46" height="22" alt="Java"></picture>&nbsp;&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-cpp-dark.svg"><img src="art/b-cpp-light.svg" width="49" height="22" alt="C++"></picture>&nbsp;&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-kotlin-dark.svg"><img src="art/b-kotlin-light.svg" width="59" height="22" alt="Kotlin"></picture>&nbsp;&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-react-native-dark.svg"><img src="art/b-react-native-light.svg" width="102" height="22" alt="React Native"></picture><br>
  <picture><source media="(prefers-color-scheme: dark)" srcset="art/b-plutosdr-dark.svg"><img src="art/b-plutosdr-light.svg" width="78" height="22" alt="PlutoSDR"></picture>&nbsp;&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-esp32-dark.svg"><img src="art/b-esp32-light.svg" width="56" height="22" alt="ESP32"></picture>&nbsp;&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-wifi-csi-dark.svg"><img src="art/b-wifi-csi-light.svg" width="73" height="22" alt="WiFi CSI"></picture><br>
  <picture><source media="(prefers-color-scheme: dark)" srcset="art/b-pytorch-dark.svg"><img src="art/b-pytorch-light.svg" width="73" height="22" alt="PyTorch"></picture>&nbsp;&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-litert-dark.svg"><img src="art/b-litert-light.svg" width="61" height="22" alt="LiteRT"></picture>&nbsp;&nbsp;&nbsp;<picture><source media="(prefers-color-scheme: dark)" srcset="art/b-qiskit-dark.svg"><img src="art/b-qiskit-light.svg" width="57" height="22" alt="Qiskit"></picture>
</p>

<h3 align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="art/h-courses-dark.svg"><img src="art/h-courses-light.svg" width="364" height="48" alt="Coursework"></picture></h3>

<p align="center">Programming assignments from my courses at Seoul National University, under <a href="https://github.com/justaoj/snu_coursework">snu_coursework</a>.</p>

<table align="center">
  <tr>
    <th align="left">Semester</th>
    <th align="left">Course</th>
    <th align="left">Languages</th>
  </tr>
  <tr>
    <td>Spring 2023</td>
    <td><a href="https://github.com/justaoj/snu_coursework/tree/main/2023-1_computing-basics">Basic Computing</a></td>
    <td>Python (Colab)</td>
  </tr>
  <tr>
    <td>Fall 2023</td>
    <td><a href="https://github.com/justaoj/snu_coursework/tree/main/2023-2_computer-programming">Computer Programming</a></td>
    <td>C++ · Java</td>
  </tr>
  <tr>
    <td>Spring 2024</td>
    <td><a href="https://github.com/justaoj/snu_coursework/tree/main/2024-1_logic-design">Logic Design</a></td>
    <td>Verilog</td>
  </tr>
  <tr>
    <td>Fall 2024</td>
    <td><a href="https://github.com/justaoj/snu_coursework/tree/main/2024-2_data-structures">Data Structures</a></td>
    <td>Java</td>
  </tr>
  <tr>
    <td>Fall 2024</td>
    <td><a href="https://github.com/justaoj/snu_coursework/tree/main/2024-2_programming-practice">Programming Practice</a></td>
    <td>C</td>
  </tr>
  <tr>
    <td>Fall 2025</td>
    <td><a href="https://github.com/justaoj/snu_coursework/tree/main/2025-2_algorithms">Algorithms</a></td>
    <td>Python</td>
  </tr>
  <tr>
    <td>Spring 2026</td>
    <td><a href="https://github.com/justaoj/snu_coursework/tree/main/2026-1_computer-architecture">Computer Architecture</a></td>
    <td>RISC-V assembly · Verilog · C</td>
  </tr>
  <tr>
    <td>Fall 2026</td>
    <td><a href="https://github.com/justaoj/snu_coursework/tree/main/2026-2_mobile-computing">Mobile Computing and Its Applications</a></td>
    <td>Python (PyTorch · LiteRT)</td>
  </tr>
  <tr>
    <td>Fall 2026</td>
    <td><a href="https://github.com/justaoj/snu_coursework/tree/main/2026-2_swpp">Principles and Practices of Software Development</a></td>
    <td>Python (Django · LangGraph) · Kotlin</td>
  </tr>
</table>
