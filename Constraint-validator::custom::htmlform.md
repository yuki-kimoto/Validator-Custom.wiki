=head2 Constraints of deprecated Validator::Custom::HTMLForm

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

    date => sub {
        my ($values, $options) = @_;
        
        my ($year, $month, $day) = @$values;
        $options ||= {};
        
        require Date::Calc;
        my $is_valid = Date::Calc::check_date($year, $month, $day) ? 1 : 0;
        my $value;
        if ($is_valid) {
            my $class = $options->{datetime_class} || '';
            if ($class eq 'DateTime') {
                require DateTime;

                my %date = (
                    year  => $year,
                    month => $month,
                    day   => $day,
                );
                if ($options->{time_zone}) {
                    $date{time_zone} = $options->{time_zone};
                }
                $value = $class->new(%date);
            }
            elsif ($class eq 'Time::Piece') {
                require Time::Piece;
                $value = sprintf "%04d-%02d-%02d 00:00:00", $year, $month, $day;
                $value = $class->strptime($value, "%Y-%m-%d %H:%M:%S");
            }
            else {
                $value = sprintf "%04d-%02d-%02d 00:00:00", $year, $month, $day;
            }
        }
        return [$is_valid, $value];
    },

    time => sub {
        my ($hour, $min, $sec) = @{$_[0]};
        $hour ||= 0;
        $min  ||= 0;
        $sec  ||= 0;

        require Date::Calc;
        my $value = Date::Calc::check_time($hour, $min, $sec) ? 1 : 0;
        my $time = $value ? sprintf("%02d:%02d:%02d", $hour, $min, $sec) : undef;
        return [$value, $time];
    },

    datetime => sub {
        my ($values, $options) = @_;
        my ($year, $month, $day, $hour, $min, $sec) = @$values;
        $options ||= {};
        
        $hour ||= 0;
        $min  ||= 0;
        $sec  ||= 0;
        my $is_valid = Date::Calc::check_date($year, $month, $day)
                  && Date::Calc::check_time($hour, $min,   $sec) ? 1 : 0;
        my $data;
        if ($is_valid) {
            my $class = $options->{datetime_class} || '';
            if ($class eq 'DateTime') {
                require DateTime;
                
                my %date = (
                    year   => $year,
                    month  => $month,
                    day    => $day,
                    hour   => $hour,
                    minute => $min,
                    second => $sec,
                );
                if ($options->{time_zone}) {
                    $date{time_zone} = $options->{time_zone};
                }
                $data = $class->new(%date);
            }
            elsif ($class eq 'Time::Piece') {
                require Time::Piece;
                
                $data = sprintf "%04d-%02d-%02d %02d:%02d:%02d",
                    $year, $month, $day, $hour, $min, $sec;
                $data = $class->strptime($data, "%Y-%m-%d %H:%M:%S");
            }
            else {
                $data = sprintf "%04d-%02d-%02d %02d:%02d:%02d",
                    $year, $month, $day, $hour, $min, $sec;
            }
        }
        return [$is_valid, $data];
    },

    datetime_format => sub {
        my ($date, $arg) = @_;
        
        my $format;
        my $options;
        if (ref $arg eq 'ARRAY') {
            ($format, $options) = @$arg;
        }
        else {
            $format = $arg;
        }
        
        $options ||= {};        
        
        croak "Constraint 'datetime_format' needs a format argument"
          unless $format;
        
        my $module;
        if ( ref $format ) {
            $module = $format;
        }
        else {
            $module = "DateTime::Format::$format";
            eval "require $module";
            croak "Constraint 'datetime_format': failed to require $module. $@"
              if $@;
        }
        my $dt;
        eval {
            $dt = $module->parse_datetime($date);
        };
        my $is_valid = $dt ? 1 : 0;
        
        if ( $dt && $options->{time_zone} ) {
            $dt->set_time_zone( $options->{time_zone} );
        }
        return [$is_valid, $dt];
    },

    datetime_strptime => sub {
        my ($date, $arg) = @_;
        
        my $format;
        my $options;
        if (ref $arg eq 'ARRAY') {
            ($format, $options) = @$arg;
        }
        else {
            $format = $arg;
        }
        
        $options ||= {};
        
        croak "Constraint 'datetime_strptime' needs a format argument"
          unless $format;
        my $dt;
        
        require DateTime::Format::Strptime;
        eval{
            my $strp = DateTime::Format::Strptime->new(
                pattern => $format,
                on_error => 'croak'
            );
            $dt = $strp->parse_datetime($date);
        };
        
        my $is_valid = $dt ? 1 : 0;
        
        if ( $dt && $options->{time_zone} ) {
            $dt->set_time_zone( $options->{time_zone} );
        }
        return [$is_valid, $dt];
    },
