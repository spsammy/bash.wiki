=Remove Leading and Trailing Whitespace=

<pre>
################################################################################
# Remove leading and trailing spaces http://stackoverflow.com/questions/369758/how-to-trim-whitespace-from-bash-variable
function trim(){
    local text=$1;
    echo "$text" | sed 's/^ *//g'| sed 's/ *$//g'
}
</pre>

=Replace Newlines With Commas=

<pre>
################################################################################
# Replace newlines with comma
# From http://stackoverflow.com/questions/1251999/sed-how-can-i-replace-a-newline-n
function newline2comma(){
    local text=$1;
    local result=$(echo "$text" | tr '\n' ',');
    echo "${result%?}"; # remove last character http://www.cyberciti.biz/faq/bash-remove-last-character-from-string-line-word/
}
</pre>

=Ensure Trailing Slash=

<pre>
# Ensure sourceDir ends in a slash
if [[ "$sourceDir" == */ ]]; then
    echo "SourceDir already has trailing slash present!";
else
    sourceDir="$sourceDir/";
    echo "Added trailing slash: [$sourceDir]";
fi
</pre>