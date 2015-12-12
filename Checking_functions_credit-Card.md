=head1 Constraint Credit Card

=head3 C<credit_card>

Check with L<Business::CreditCard>.

  $vc->add_check(credit_card => sub {
    my ($vc, $value) = @_;
    require Business::CreditCard;
    return 0 unless $value;
    return Business::CreditCard::validate($value) ? 1 : 0;
  });

  my $card_number = '378282246310005';
  my $is_valid = $vc->check($card_number, 'credit_card');
