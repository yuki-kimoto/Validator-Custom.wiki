    email => sub {
        require Email::Valid;
        return 0 unless $_[0];
        return Email::Valid->address(-address => $_[0]) ? 1 : 0;
    },

    email_mx => sub {
        require Email::Valid;
        return 0 unless $_[0];
        return Email::Valid->address(-address => $_[0], -mxcheck => 1) ? 1 : 0;
    },

    email_loose => sub {
        require Email::Valid::Loose;
        return 0 unless $_[0];
        return Email::Valid::Loose->address($_[0]) ? 1 : 0;
    },

    email_loose_mx => sub {
        require Email::Valid::Loose;
        return 0 unless $_[0];
        return Email::Valid::Loose->address(-address => $_[0], -mxcheck => 1) ? 1 : 0;
    },

=head3 C<email>

Check with L<Email::Valid>.

    my $data = {mail => 'a@somehost.com'};
    my $rule => [
        mail => [
            'email'
        ]
    ];

=head2 C<email_mx>

check with L<Email::Valid>, including  mx check.

    my $data = {mail => 'a@somehost.com'};
    my $rule => [
        mail => [
            'email_mx'
        ]
    ];

=head2 C<email_loose>

check with L<Email::Valid::Loose>.

    my $data = {mail => 'a.@somehost.com'};
    my $rule => [
        mail => [
            'email_loose'
        ]
    ];

=head2 C<email_loose_mx>

    my $data = {mail => 'a.@somehost.com'};
    my $rule => [
        mail => [
            'email_loose'
        ]
    ];
