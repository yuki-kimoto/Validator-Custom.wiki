=encoding UTF-8

=head1 Checking functions - Japanese

=head2 Hiragana

Check if value is Japanese hiragana.

  $vc->add_check(hiragana => sub {
    my ($vc, $value) = @_;
    
    return $value =~ /^\p{InHiragana}+$/
  });

  my $name = 'たなかたろう';
  my $is_valid = $vc->check($name, 'hiragana');

=head2 Katakana

Check if value is Japanese katakana.

  $vc->add_check(katakana => sub {
    my ($vc, $value) = @_;

    return $value =~ /^\p{InKatakana}+$/
  });

  my $name = 'タナカタロウ';
  my $is_valid = $vc->check($name, 'katakana');
