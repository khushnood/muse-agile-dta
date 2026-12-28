# MUSE-AGILE

**Multi-dataset Unified Self-Evolving Agent-Guided Integrated Learning Engine for Drug-Target Affinity Prediction**

MUSE-AGILE is a framework for multi-dataset drug-target affinity (DTA) prediction that supports unified training across heterogeneous datasets, zero-shot evaluation, and multi-target / anti-target/ personalised drug repurposing.

---

## Features

- Unified multi-dataset training (Davis, KIBA, BindingDB, etc.) with consistent pKd labeling
- Self-evolving / agent-guided biomolecule encoder which helps in generalization. 
- Zero-shot evaluation on held-out datasets competitive performance with SOTA models
- Multi-target drug repurposing with optional anti-target soft penalty for personalized repurposing, tested on recently developed **Daraxonrasib** ranked 45 among 7700 molecules.
- Tested on OOD data such as Chinese traditional medicine (TCM), and Food compounds from Foodb.
---

## Installation

```bash
# Clone the repository
## Download the data from release: https://github.com/khushnood/muse-agile-dta/releases/tag/%23muse-aglie-data
## Unzip the source code
# Create and activate environment (recommended)
conda create -n muse-agile python=3.10
conda activate muse-agile

# Install PyTorch (CUDA 12.8 example – adjust for your system)
pip install torch==2.11.0+cu128 torchvision==0.26.0+cu128 --index-url https://download.pytorch.org/whl/cu128

# Install remaining dependencies
pip install -r requirements.txt
'''
#Training on multi-dataset
python main_muse_agile_wgl.py train \
    --train-csv data/davis_80_train.tab \
                data/kiba_pkd_80_train.tab \
                data/bindingdb_kd_80_train.tab \
    --encoder best_encoder_evolved_pharmac.py \
    --run 1

#Zero-shot Evaluation (Pretrained Models)
python main_muse_agile_wgl.py zeroshot \
    --model-path pretrained_models/muse_agile_5ds_wgl/ \
    --test-csv davis_test_tmp=../data/davis_test.tab \
               kiba_pkd_test=../data/kiba_pkd_80_test.tab \
    --output-dir zero_shot_results/my_run/

#Multi-Target and antitarget/ personalised Drug Repurposing
##MUSE-AGILE-WGL
python main_multi_anti_target_repurposing_wgl.py \
    --desired_targets multi_target_pancreatic_all.csv \
    --anti_targets anti_targets_pancreatic_cancer.csv \
    --dataset ../data/fda_approved_drug_list_broad_institute_2025.tab \
    --model pretrained_models/muse_agile_5ds_wgl \
    --top_k 1000 \
    --output repurpose_results/multi_target_pancreatic_wgl.csv \
    --p_type 3 \
    --anti_target_weight 0.10 \
    --anti_pkd_filter 7.0

##MUSE-AGILE-WOGL
python main_multi_anti_target_repurposing_wogl.py \
    --desired_targets multi_target_pancreatic_all.csv \
    --anti_targets anti_targets_pancreatic_cancer.csv \
    --dataset ../data/fda_approved_drug_list_broad_institute_2025.tab \
    --model pretrained_models/muse_agile_5ds_wogl_pharmaco_only \
    --top_k 1000 \
    --output repurpose_results/multi_target_pancreatic_wogl.csv \
    --p_type 3 \
    --anti_target_weight 0.10 \
    --anti_pkd_filter 7.0

##Multi-target only (no anti-target penalty)
python main_multi_anti_target_repurposing_wogl.py \
    --desired_targets multi_target_pancreatic_all.csv \
    --anti_targets anti_targets_pancreatic_cancer.csv \
    --dataset ../data/fda_approved_drug_list_broad_institute_2025.tab \
    --model pretrained_models/muse_agile_5ds_wogl_pharmaco_only \
    --top_k 1000 \
    --output repurpose_results/multi_target_only_wogl.csv \
    --p_type 3 \
    --anti_target_weight 0.10
