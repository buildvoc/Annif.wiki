# Create a projects.cfg file

Use a text editor to create a projects.cfg file within the Annif-tutorial directory.

If you use the stw-zbw data set, use the following contents:

[stw-tfidf-en]

name=STW TFIDF project

language=en

backend=tfidf

vocab=stw-en

analyzer=snowball(english))

# Test that Annif can read the projects.cfg file

On the CLI, go to the Annif-tutorial directory (where you put the projects.cfg file) using the cd command and run this command:

annif list-projects

You should see a list with one entry, which is your defined project.

# Load the vocabulary

Annif needs to know the vocabulary to use. We will load it from a SKOS file.

If you use the stw-zbw data set, run this command:

annif loadvoc stw-tfidf-en data-sets/stw-zbw/stw-skos.ttl
This should take less than 2 minutes for YSO and less than a minute for STW. No output means the operation was succesful.

You only have to do this once for a particular vocabulary. You can now reuse the same vocabulary (by using the same vocab= value) in other projects.

# Train the project using sample data

Now we can train the project. We will use training files that contain titles and subjects extracted from metadata records (around 2 million for yso-nlf and 1 million for stw-zbw). However, we will first try with just a small training file based on 100,000 records to test the process.

If you use the yso-nlf data set, run this command:

annif train yso-tfidf-en data-sets/yso-nlf/yso-finna-small.tsv.gz
If you use the stw-zbw data set, run this command:

annif train stw-tfidf-en data-sets/stw-zbw/stw-econbiz-small.tsv.gz
Training should take around a minute.

#  Test the project

Once training is completed, we can try the model on some example sentence.

f you use the stw-zbw data set, run this command:

echo "Machine learning algorithms build a mathematical model based on sample data" | annif suggest stw-tfidf-en

You can of course try any sentence or even just a single word.

# Train the project using the full training data

