<!-- <style>
.anchor,
.octicon-link {
  display: none !important;
}
</style> -->

<style>
/* Evaluation sample tables */
.audio-table-scroll {
  overflow: auto;
  width: 100%;
  max-width: 100%;
  max-height: 68vh;   /* keep the horizontal scrollbar reachable */
  border-top: 1px solid #e5e7eb;
  border-bottom: 1px solid #e5e7eb;
}

.audio-table {
  border-collapse: collapse;
  text-align: center;
  width: max-content;
  table-layout: fixed;
}

/* Sticky header row */
.audio-table tr:first-child th {
  position: sticky;
  top: 0;
  z-index: 3;
  background: #fff;
}

/* Sticky model/condition column */
.audio-table th:first-child,
.audio-table td:first-child {
  position: sticky;
  left: 0;
  z-index: 2;
  background: #fff;

  min-width: 170px;
  width: 170px;
  max-width: 170px;

  /* allow long labels such as "Scale-matched enrollment" to wrap */
  white-space: normal;
  overflow-wrap: anywhere;
  line-height: 1.25;
  padding-left: 8px;
  padding-right: 8px;
}

/* top-left cell must stay above both sticky directions */
.audio-table tr:first-child th:first-child {
  z-index: 4;
}

/* Narrower sample columns */
.audio-table th:not(:first-child),
.audio-table td:not(:first-child) {
  min-width: 175px;
  width: 175px;
  max-width: 175px;
  white-space: nowrap;
  padding-left: 5px;
  padding-right: 5px;
}

/* Compact native audio player */
.audio-table audio {
  width: 160px;
  max-width: 160px;
}
</style>
# Can Pretrained Speech Enhancement Models perform Target Speaker Extraction?

### ICASSP 2027
<a href="2026_ICASSP.pdf" target="_blank">📄 Paper</a>

## Abstract
Speech enhancement (SE) and target speaker extraction (TSE) share the objective of recovering desired speech from corrupted input signals, but are generally trained with different data and objectives. In this work, we investigate whether pretrained SE models can perform TSE without any TSE-specific training. We find that this capability appears in WavLM-based SE models, while other evaluated SE models fail to utilize enrollment speech for target extraction. Motivated by the overlapped-speech pretraining of WavLM, we conduct a series of analyses to examine how enrollment information contributes to the transferred TSE capability. Experimental results show that the models utilize enrollment speech for target speaker selection, and that acoustic conditions of the enrollment affect extraction performance under severe interference. We further show that the downstream representation design also influences TSE performance, where information reduction effective for SE can be unfavorable for TSE. Finally, evaluation on a standard TSE benchmark demonstrates that SE-only models achieve meaningful target extraction performance compared with models explicitly trained for TSE.


<h2>Analysis</h2>

<h3>Effect of enrollment</h3>

<p>
The following histograms show how target enrollment changes the behavior of PASE
at <strong>-5 dB SIR</strong>. Without enrollment, the model often retains the
interfering speaker, leading to high CER and low speaker similarity. Providing
target enrollment shifts the CER distribution toward lower error rates and the
SECS distribution toward higher similarity, showing that PASE can use enrollment
speech for target speaker selection despite being trained only for speech enhancement.
</p>

<div style="display: flex; gap: 20px; justify-content: center; align-items: flex-start; flex-wrap: wrap;">
  <div style="flex: 1 1 420px; max-width: 48%;">
    <img src="figure/sir_minus5_cer_hist_pase.png"
         alt="PASE CER distribution with and without enrollment at -5 dB SIR"
         style="width: 100%; height: auto;">
  </div>

  <div style="flex: 1 1 420px; max-width: 48%;">
    <img src="figure/sir_minus5_secs_hist_pase.png"
         alt="PASE SECS distribution with and without enrollment at -5 dB SIR"
         style="width: 100%; height: auto;">
  </div>
</div>

<p style="text-align: center; font-size: 0.95em;">
PASE at -5 dB SIR: CER (left) and SECS (right) distributions,
comparing no enrollment and target enrollment.
</p>


<h3>Effect of enrollment scale</h3>

<p>
We next analyze the effect of <strong>scale-matched enrollment</strong>, where the
enrollment level is matched to the target speech level in the mixture. The analysis
is performed at <strong>-10 dB SIR</strong>, where the target speaker is substantially
weaker than the interferer. For both SEROM and PASE, scale matching shifts the CER
distribution toward lower error rates and the SECS distribution toward higher
target-speaker similarity, indicating that enrollment level provides an additional
cue under severe interference.
</p>

<h4>SEROM</h4>

<div style="display: flex; gap: 20px; justify-content: center; align-items: flex-start; flex-wrap: wrap;">
  <div style="flex: 1 1 420px; max-width: 48%;">
    <img src="figure/sir_minus10_cer_hist_serom.png"
         alt="SEROM CER distribution with standard and scale-matched enrollment at -10 dB SIR"
         style="width: 100%; height: auto;">
  </div>

  <div style="flex: 1 1 420px; max-width: 48%;">
    <img src="figure/sir_minus10_secs_hist_serom.png"
         alt="SEROM SECS distribution with standard and scale-matched enrollment at -10 dB SIR"
         style="width: 100%; height: auto;">
  </div>
</div>

<p style="text-align: center; font-size: 0.95em;">
SEROM at -10 dB SIR: CER (left) and SECS (right) distributions,
comparing standard and scale-matched enrollment.
</p>


<h4>PASE</h4>

<div style="display: flex; gap: 20px; justify-content: center; align-items: flex-start; flex-wrap: wrap;">
  <div style="flex: 1 1 420px; max-width: 48%;">
    <img src="figure/sir_minus10_cer_hist_pase.png"
         alt="PASE CER distribution with standard and scale-matched enrollment at -10 dB SIR"
         style="width: 100%; height: auto;">
  </div>

  <div style="flex: 1 1 420px; max-width: 48%;">
    <img src="figure/sir_minus10_secs_hist_pase.png"
         alt="PASE SECS distribution with standard and scale-matched enrollment at -10 dB SIR"
         style="width: 100%; height: auto;">
  </div>
</div>

<p style="text-align: center; font-size: 0.95em;">
PASE at -10 dB SIR: CER (left) and SECS (right) distributions,
comparing standard and scale-matched enrollment.
</p>

## Models
CVAE: "Towards Complex-Valued VAE-Based Distillation for Representation Learning in Speech Enhancement" in ITG, 2025 <br>
LCT-GAN: “Study of Lightweight Transformer Architectures for Single-Channel Speech Enhancement” in EUSIPCO, 2025 <br>
PASE: “PASE: Leveraging the Phonological Prior of WavLM for Low-Hallucination Generative Speech Enhancement” in AAAI, 2026 <br>
SEROM: "SEROM: Speech enhancement with representation optimized SSL modeling" in IWAENC, 2026 <br>
SEMamba++: “Universal speech enhancement with regression and generative mamba” in INTERSPEECH, 2025 <br>
SoloSpeech: “SoloSpeech: Enhancing intelligibility and quality in target speech extraction through a cascaded generative pipeline” in IEEE TASLP, 2026 <br>
SEF-PNet: "SEF-PNet:Speaker encoder-free personalized speech enhancement with local and global contexts aggregation" in ICASSP, 2025 <br>


### Evaluation samples

<div class="audio-table-scroll">
<table class="audio-table">
<tr>
<th>Model / Condition</th>
<th>1</th>
<th>2</th>
<th>3</th>
<th>4</th>
<th>5</th>
<th>6</th>
<th>7</th>
<th>8</th>
<th>9</th>
<th>10</th>
</tr>
<tr>
<td><strong>Input (Mixture)</strong></td>
<td><audio controls preload="none"><source src='./demo_sample/input_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/input_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/input_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/input_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/input_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/input_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/input_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/input_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/input_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/input_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td><strong>Target</strong></td>
<td><audio controls preload="none"><source src='./demo_sample/target_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/target_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/target_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/target_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/target_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/target_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/target_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/target_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/target_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/target_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td><strong>SEROM</strong><br>No enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/serom_no_enroll_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_no_enroll_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_no_enroll_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_no_enroll_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_no_enroll_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_no_enroll_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_no_enroll_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_no_enroll_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_no_enroll_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_no_enroll_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td>Enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td>Scale-matched enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_scale_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_scale_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_scale_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_scale_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_scale_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_scale_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_scale_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_scale_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_scale_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/serom_enroll_scale_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td><strong>PASE</strong><br>No enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/pase_no_enroll_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_no_enroll_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_no_enroll_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_no_enroll_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_no_enroll_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_no_enroll_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_no_enroll_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_no_enroll_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_no_enroll_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_no_enroll_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td>Enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td>Scale-matched enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_scale_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_scale_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_scale_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_scale_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_scale_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_scale_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_scale_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_scale_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_scale_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/pase_enroll_scale_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td><strong>LCT-GAN</strong><br>No enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_no_enroll_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_no_enroll_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_no_enroll_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_no_enroll_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_no_enroll_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_no_enroll_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_no_enroll_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_no_enroll_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_no_enroll_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_no_enroll_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td>Enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td>Scale-matched enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_scale_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_scale_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_scale_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_scale_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_scale_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_scale_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_scale_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_scale_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_scale_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/lctgan_enroll_scale_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td><strong>SEMamba++</strong><br>No enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_no_enroll_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_no_enroll_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_no_enroll_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_no_enroll_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_no_enroll_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_no_enroll_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_no_enroll_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_no_enroll_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_no_enroll_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_no_enroll_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td>Enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td>Scale-matched enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_scale_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_scale_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_scale_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_scale_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_scale_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_scale_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_scale_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_scale_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_scale_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/semembapp_enroll_scale_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td><strong>CVAE</strong><br>No enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/vae_no_enroll_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_no_enroll_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_no_enroll_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_no_enroll_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_no_enroll_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_no_enroll_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_no_enroll_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_no_enroll_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_no_enroll_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_no_enroll_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td>Enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td>Scale-matched enrollment</td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_scale_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_scale_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_scale_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_scale_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_scale_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_scale_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_scale_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_scale_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_scale_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample/vae_enroll_scale_10.wav' type='audio/wav'></audio></td>
</tr>
</table>
</div>
<!--
<h3>Robustness to Recording Mismatch and Partial Overlap</h3>
To examine the robustness of the TSE capability beyond the controlled setting, we evaluate SEROM under two additional conditions on the SIR-controlled test set: **Reverb**, where reverberation is applied only to the target speech in the mixture while the enrollment remains clean, and **Delay**, where a 1-s interferer-only segment is inserted between the enrollment and the mixture. Results are averaged over all SIRs, using a 3-s enrollment.
<table>
  <thead>
    <tr>
      <th align="center">Input</th>
      <th align="center">Condition</th>
      <th align="center">DNSMOS ↑</th>
      <th align="center">UTMOS ↑</th>
      <th align="center">SECS ↑</th>
      <th align="center">CER / WER (%) ↓</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="middle" rowspan="2">Enrollment</td>
      <td align="center">Reverb</td>
      <td align="center">3.20</td>
      <td align="center">3.41</td>
      <td align="center">0.46</td>
      <td align="center">46.92 / 62.42</td>
    </tr>
    <tr>
      <td align="center">Delay</td>
      <td align="center">3.23</td>
      <td align="center">3.46</td>
      <td align="center">0.56</td>
      <td align="center">34.67 / 44.21</td>
    </tr>
    <tr>
      <td align="center" valign="middle" rowspan="2">Scale-matched</td>
      <td align="center">Reverb</td>
      <td align="center">3.19</td>
      <td align="center">3.37</td>
      <td align="center">0.48</td>
      <td align="center">45.36 / 60.47</td>
    </tr>
    <tr>
      <td align="center">Delay</td>
      <td align="center">3.24</td>
      <td align="center">3.44</td>
      <td align="center">0.59</td>
      <td align="center">30.50 / 39.57</td>
    </tr>
  </tbody>
</table>
Both conditions degrade intelligibility and speaker similarity compared with the standard setting (Enroll: CER 22.95%, SECS 0.68), with a larger drop under reverberation, indicating that a mismatch in recording conditions between the enrollment and the target speech hinders target extraction. Perceptual quality metrics remain largely unchanged.
-->
<h3>Effect of Enrollment Duration</h3>

We further evaluate SEROM with enrollment durations of 1, 3, and 6 s on the SIR-controlled test set. Results are averaged over all SIRs.

<table>
  <thead>
    <tr>
      <th align="center">Input</th>
      <th align="center">Duration</th>
      <th align="center">DNSMOS ↑</th>
      <th align="center">UTMOS ↑</th>
      <th align="center">SECS ↑</th>
      <th align="center">CER / WER (%) ↓</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="middle" rowspan="3">Enrollment</td>
      <td align="center">1 s</td>
      <td align="center">3.24</td>
      <td align="center">3.56</td>
      <td align="center">0.54</td>
      <td align="center">38.09 / 50.57</td>
    </tr>
    <tr>
      <td align="center">3 s</td>
      <td align="center">3.23</td>
      <td align="center">3.50</td>
      <td align="center">0.68</td>
      <td align="center">22.95 / 31.32</td>
    </tr>
    <tr>
      <td align="center">6 s</td>
      <td align="center">3.24</td>
      <td align="center">3.46</td>
      <td align="center">0.76</td>
      <td align="center">12.48 / 18.23</td>
    </tr>
    <tr>
      <td align="center" valign="middle" rowspan="3">Scale-matched</td>
      <td align="center">1 s</td>
      <td align="center">3.24</td>
      <td align="center">3.55</td>
      <td align="center">0.55</td>
      <td align="center">37.15 / 49.35</td>
    </tr>
    <tr>
      <td align="center">3 s</td>
      <td align="center">3.24</td>
      <td align="center">3.48</td>
      <td align="center">0.71</td>
      <td align="center">19.22 / 26.66</td>
    </tr>
    <tr>
      <td align="center">6 s</td>
      <td align="center">3.24</td>
      <td align="center">3.48</td>
      <td align="center">0.78</td>
      <td align="center">8.35 / 12.87</td>
    </tr>
  </tbody>
</table>

Longer enrollment consistently improves intelligibility and speaker similarity, as it provides more speaker information for the model to refer to. The benefit of scale matching also grows with enrollment duration, reducing CER by 0.94, 3.73, and 4.13 percentage points for 1-, 3-, and 6-s enrollments, respectively. Perceptual quality metrics remain stable across durations.

<h3>TSE-trained SEROM</h3>

<p>
To further examine the potential of the SEROM architecture for TSE, we train a TSE-specific variant on Libri2Mix train-100. The model follows the SEROM w/o CTC architecture, while a speaker embedding extracted by ECAPA-TDNN is projected and added to each decoder block for target-speaker conditioning. Despite using substantially less training data than SoloSpeech, which is trained on train-360, the model achieves better DNSMOS, UTMOS, and CER/WER, with slightly lower SECS.
</p>

<table>
  <thead>
    <tr>
      <th align="center">Model</th>
      <th align="center">Training set</th>
      <th align="center">DNSMOS ↑</th>
      <th align="center">UTMOS ↑</th>
      <th align="center">SECS ↑</th>
      <th align="center">CER / WER (%) ↓</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">SoloSpeech</td>
      <td align="center">train-360</td>
      <td align="center">3.22</td>
      <td align="center">3.56</td>
      <td align="center"><strong>0.71</strong></td>
      <td align="center">12.04 / 19.54</td>
    </tr>
    <tr>
      <td align="center">SEROM-TSE</td>
      <td align="center">train-100</td>
      <td align="center"><strong>3.26</strong></td>
      <td align="center"><strong>3.57</strong></td>
      <td align="center">0.699</td>
      <td align="center"><strong>6.85 / 11.90</strong></td>
    </tr>
  </tbody>
</table>

<p>
These results suggest that the SEROM architecture itself is also highly effective for explicit TSE training, beyond the transferable TSE capability observed after SE-only training.
</p>
### Libri2Mix samples
<div class="audio-table-scroll">
<table class="audio-table">
<tr>
<th>Model</th>
<th>1</th>
<th>2</th>
<th>3</th>
<th>4</th>
<th>5</th>
<th>6</th>
<th>7</th>
<th>8</th>
<th>9</th>
<th>10</th>
</tr>
<tr>
<td><strong>Input (Mixture)</strong></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/input_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/input_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/input_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/input_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/input_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/input_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/input_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/input_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/input_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/input_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td><strong>Target</strong></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/target_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/target_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/target_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/target_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/target_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/target_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/target_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/target_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/target_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/target_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td><strong>SEF-PNet</strong></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/sefpnet_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/sefpnet_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/sefpnet_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/sefpnet_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/sefpnet_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/sefpnet_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/sefpnet_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/sefpnet_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/sefpnet_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/sefpnet_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td><strong>SoloSpeech</strong></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/solospeech_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/solospeech_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/solospeech_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/solospeech_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/solospeech_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/solospeech_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/solospeech_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/solospeech_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/solospeech_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/solospeech_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td><strong>SEROM</strong></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_notrim_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_notrim_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_notrim_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_notrim_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_notrim_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_notrim_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_notrim_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_notrim_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_notrim_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_notrim_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td><strong>SEROM + Scale-matched</strong></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_scale_notrim_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_scale_notrim_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_scale_notrim_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_scale_notrim_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_scale_notrim_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_scale_notrim_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_scale_notrim_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_scale_notrim_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_scale_notrim_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/serom_libri2mix_scale_notrim_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td><strong>PASE</strong></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_10.wav' type='audio/wav'></audio></td>
</tr>
<tr>
<td><strong>PASE + Scale-matched</strong></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_scale_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_scale_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_scale_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_scale_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_scale_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_scale_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_scale_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_scale_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_scale_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/pase_libri2mix_scale_10.wav' type='audio/wav'></audio></td>
</tr>
  <tr>
<td><strong>TSE-trained SEROM</strong></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/seromi_woctc_libri2mix_1.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/seromi_woctc_libri2mix_2.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/seromi_woctc_libri2mix_3.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/seromi_woctc_libri2mix_4.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/seromi_woctc_libri2mix_5.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/seromi_woctc_libri2mix_6.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/seromi_woctc_libri2mix_7.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/seromi_woctc_libri2mix_8.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/seromi_woctc_libri2mix_9.wav' type='audio/wav'></audio></td>
<td><audio controls preload="none"><source src='./demo_sample_libri2mix/seromi_woctc_libri2mix_10.wav' type='audio/wav'></audio></td>
</tr>
</table>
</div>

