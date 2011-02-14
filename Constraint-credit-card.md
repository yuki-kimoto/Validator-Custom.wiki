=head1 Constraint Credit Card

=head3 C<credit_card>

Check with L<Business::CreditCard>.

    my $data = {card_number => '378282246310005'};
    my $rule => [
        credit_card => [
            'card_number'
        ]
    ];

Constraint

    credit_card => sub {
        require Business::CreditCard;
        return 0 unless $_[0];
        return Business::CreditCard::validate($_[0]) ? 1 : 0;
    },
