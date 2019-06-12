# Create a new Kaldi experiment on Fatiha

There is a script for creating a new kaldi project for Fatiha (or Quran) recognintion. All you need is copy s5 
folder with new name, i.e.

```bash
cd /home/hqa/asr/kaldi/egs/hqa
cp -a s5 s5_my_new_experiment && cd s5_my_new_experiment
# edit config and parameters of your experiment in run.sh and conf folder
```

# Run Kaldi with mp3 files

Try to convert mp3 files to wav. Kaldi can do it [on-fly](https://www.eleanorchodroff.com/tutorial/kaldi/kaldi-training2.html). But it's may be easier to convert them all at once by `sox` tool.

# See alignment results

`ali-to-phones --per-frame=true <path to mdl model> ark:"gunzip -c <path to ali gzip>|" ark,t:- | less`

Example:

`ali-to-phones --per-frame=true exp/mono/final.mdl ark:"gunzip -c exp/mono/ali.1.gz|" ark,t:- | less`

# See predicted words (?)
`lattice-best-path --lm-scale=17 --word-symbol-table=exp/mono/graph/words.txt 'ark:gunzip -c exp/mono/decode/lat.*.gz|' ark,t:exp/mono/decode/scoring/17.tra | less`

# See decoded phonemes
`lattice-1best ark:"gunzip -c exp/mono_fbank_lda/decode/lat.1.gz |" ark:- | nbest-to-linear ark:- ark:- | ali-to-phones --per-frame exp/mono_fbank_lda/final.mdl ark:- ark,t:- | less`
